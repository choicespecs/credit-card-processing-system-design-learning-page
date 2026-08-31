---
navLabel: "Disputes & Chargebacks"
title: Disputes, Chargebacks & Refunds — Reversing Money Correctly
teaser: A cardholder tells their bank a charge was wrong; weeks after the money settled, it has to flow backwards through the same chain — how do you model that lifecycle, meet every network deadline, and keep the ledger honest?
category: auxiliary
order: 2
techChoices: ["Refund vs. Reversal vs. Chargeback", "Dispute State Machine", "Network Deadline Timers (SLA)", "Representment & Evidence", "Liability Shift", "Merchant Reserve / Clawback", "Chargeback-Ratio Monitoring"]
---

## Overview

This is the auth-and-settlement pipeline run in reverse, under someone
else's clock. A **refund** is the merchant voluntarily returning money. A
**chargeback** is the *issuer* forcibly pulling settled funds back on the
cardholder's claim — and it arrives weeks after settlement, with the money
already paid out to the merchant, on a lifecycle governed by network rules
with **hard deadlines** at every step. Miss a deadline and you lose by
default regardless of merit.

The interview signal is three things: distinguishing refund / auth-
reversal / chargeback precisely; modeling the dispute as a **state
machine driven by network events and expiring timers**; and knowing where
the money sits at each stage — because the processor has often already
paid the merchant and now has to claw it back or eat the loss.

## What This Subsystem Has To Do

Inputs: cardholder-initiated disputes arriving from the network, and
merchant-initiated refunds from the API. The job: **model each case's
lifecycle, move money the right direction at the right stage, enforce
every network deadline with timers, let the merchant submit evidence to
contest (representment), track who bears the loss (liability), and recover
funds from a merchant who's already been paid — while keeping every step
double-entered in the ledger.**

- **Manual handling** — support agents process refunds and disputes by
  hand against network portals. Works at tiny volume; at scale it misses
  deadlines, applies money movements inconsistently, and can't be
  audited.
- **Refund-only automation** — automate merchant refunds, handle
  chargebacks manually. Refunds are the easy half; chargebacks are where
  the deadlines, the money-already-gone problem, and the network protocol
  actually live.
- **Full dispute state machine synced to the network** — every case is a
  persisted state machine; network notifications and deadline timers are
  the events that drive transitions; each transition books ledger entries
  and, where needed, a merchant clawback. This is the design.

```
refund:      merchant ──▶ credit cardholder ──▶ negative entry in next payout
chargeback:  issuer ──▶ network ──▶ processor debits merchant funds ──▶ merchant contests? ──▶ evidence to network ──▶ issuer/arbitration decides
```

## API Design

```
POST /payments/{id}/refunds
  Headers: Idempotency-Key: ...
  Body: { amount_minor: 4200, reason: "customer_request" }
  -> 201 { refund_id, status: "pending", expected_settlement: "T+1" }

# dispute lifecycle is mostly inbound (network -> us), surfaced to merchants:
GET  /disputes/{id}
  -> { id, payment_id, stage: "inquiry" | "chargeback" | "representment" | "pre_arbitration" | "arbitration" | "won" | "lost",
       amount_minor, reason_code: "10.4", evidence_due_by: "2026-09-07T23:59:59Z",
       liability: "merchant" | "processor" | "issuer", funds_state: "withheld" | "reversed" | "restored" }

POST /disputes/{id}/evidence         Body: { text, documents: [ ... ] }   # representment
POST /disputes/{id}/accept           # concede; skip representment

# webhook out to merchant:  dispute.created / dispute.evidence_due / dispute.closed
```

`evidence_due_by` is the field the whole system orbits — a timer, not a
suggestion. `funds_state` makes explicit where the money is: withheld from
the merchant, reversed to the cardholder, or restored on a win.

## Database Schema

```sql
CREATE TABLE refunds (
  id            UUID PRIMARY KEY,
  payment_id    UUID NOT NULL,
  amount_minor  BIGINT NOT NULL,
  currency      CHAR(3) NOT NULL,
  state         TEXT NOT NULL,          -- 'pending' | 'settled' | 'failed'
  ledger_txn_id UUID,
  created_at    TIMESTAMPTZ NOT NULL,
  UNIQUE (payment_id, id)
);

CREATE TABLE disputes (
  id              UUID PRIMARY KEY,
  payment_id      UUID NOT NULL,
  network         TEXT NOT NULL,
  reason_code     TEXT NOT NULL,         -- e.g. Visa '10.4' fraud, '13.1' merchandise not received
  stage           TEXT NOT NULL,         -- inquiry|chargeback|representment|pre_arbitration|arbitration|won|lost
  amount_minor    BIGINT NOT NULL,
  currency        CHAR(3) NOT NULL,
  liability       TEXT NOT NULL,         -- 'merchant' | 'processor' | 'issuer'
  funds_state     TEXT NOT NULL,         -- 'withheld' | 'reversed' | 'restored'
  network_case_id TEXT NOT NULL,
  opened_at       TIMESTAMPTZ NOT NULL,
  evidence_due_by TIMESTAMPTZ,           -- drives the deadline timer
  closed_at       TIMESTAMPTZ
);

CREATE TABLE dispute_events (            -- append-only: every network msg + every timer fire + every transition
  dispute_id  UUID NOT NULL,
  kind        TEXT NOT NULL,             -- 'network_notification' | 'timer' | 'transition' | 'evidence_submitted'
  from_stage  TEXT,
  to_stage    TEXT,
  payload     JSONB NOT NULL,
  at          TIMESTAMPTZ NOT NULL,
  PRIMARY KEY (dispute_id, at)
);

CREATE TABLE deadline_timers (
  dispute_id  UUID PRIMARY KEY,
  fire_at     TIMESTAMPTZ NOT NULL,
  purpose     TEXT NOT NULL             -- 'evidence_due' | 'network_response_due'
);
```

## Basic Approach — Refund In Place, Handle Chargebacks by Email

### How it works

A refund does `UPDATE payments SET status = 'refunded'` and initiates a
credit to the card. Chargebacks come in as network emails/portal entries;
an ops person reads them and reacts manually.

```
refund ──▶ mark payment refunded ──▶ credit card
chargeback ──▶ ops inbox ──▶ human logs into portal ──▶ maybe uploads something
```

### Tradeoffs

- **Pro**: Nothing to build initially.
- **Con**: `status = 'refunded'` can't represent a partial refund, a
  refund after a dispute, or a dispute that's mid-representment — the
  reality has many states and this has one flag.
- **Con**: Manual chargeback handling misses network deadlines; a missed
  `evidence_due_by` is an automatic loss.
- **Con**: No consistent money movement — refunds and reversals get
  booked ad hoc, and the ledger stops matching the network.

## Scaled Approach — A Dispute State Machine Driven by Network Events and Timers

### How it works

Every dispute is a **persisted state machine**. Two event sources drive
transitions: **network notifications** (case opened, escalated, decided)
ingested from the network's dispute API/files, and **deadline timers**
that fire when a response window closes. Every transition is a
compare-and-set on `stage` (duplicate network notifications no-op — see
Idempotency & the Payment State Machine) and appends to `dispute_events`.

Money moves per stage, each as a double-entry ledger transaction (see The
Ledger):

- **Inquiry / retrieval request** — information only, no money moves.
- **Chargeback posted** — the processor immediately **debits the
  merchant** (withhold from the next payout, or draw from the reserve) and
  the network reverses the settled funds toward the issuer. `funds_state
  = withheld`.
- **Representment** — merchant submits evidence before `evidence_due_by`;
  the system packages it to the network. If the merchant declines or the
  timer fires first, the dispute goes to `lost`.
- **Won** — funds restored to the merchant, ledger reversed again.
- **Lost / pre-arbitration / arbitration** — loss finalized against the
  liable party; arbitration adds network fees booked to whoever loses.

Refunds become a first-class object with their own `pending → settled`
states and a ledger transaction, and a guard rejects a refund whose
amount exceeds `captured − already_refunded`.

```
network notif / timer ──▶ CAS transition on dispute.stage ──▶ append dispute_event
                      ──▶ ledger txn for this stage's money movement
                      ──▶ (chargeback) withhold from merchant payout / reserve
                      ──▶ webhook merchant: dispute.created / evidence_due / closed
```

### Tradeoffs

- **Pro**: Deadlines are enforced by timers, not humans — the system
  submits or concedes before the window closes, every time.
- **Pro**: Money movement is uniform and auditable: one ledger
  transaction per stage, `funds_state` always reflects reality, and the
  event log reconstructs any case.
- **Con**: Requires an ingestion adapter per network for dispute
  notifications and evidence submission, each with its own format and
  stage vocabulary mapped onto your canonical state machine.
- **Con**: Timer infrastructure has to be genuinely reliable — a
  dropped `evidence_due` timer is a guaranteed lost dispute.

## Advanced Approach — Liability Modeling, Automated Evidence, and Reserve Management

### How it works

Three things separate a mature dispute system from a working one:

- **Liability shift, modeled explicitly.** Who eats the loss depends on
  the transaction's properties: a 3-D Secure–authenticated transaction
  shifts fraud liability to the **issuer**; an EMV chip transaction shifts
  counterfeit-fraud liability away from whoever supported chip; a
  transaction the merchant shipped with signature confirmation has strong
  representment grounds. The system stores these attributes at auth time
  and computes `liability` per dispute, which decides whether to even
  bother with representment and who gets debited.
- **Automated evidence assembly.** For common reason codes, the system
  auto-builds the representment packet from data it already holds — AVS/
  CVV match, 3-DS result, delivery tracking, prior undisputed purchases by
  the same card, the risk decision's `features_snapshot`, IP/device
  history — and submits it without a human. Humans handle only the
  ambiguous cases.
- **Reserve and clawback management.** Because the merchant was funded
  before the dispute (see Clearing & Settlement), recovery is real risk. A
  **rolling reserve** (hold X% of volume for N days) and **underwriting
  limits** are sized from the merchant's **chargeback ratio** (disputes ÷
  transactions). Crossing network thresholds (commonly ~0.9–1%) puts the
  merchant in a network monitoring program with fines; the system watches
  the ratio continuously and can auto-tighten reserves, throttle, or
  offboard before that happens. If a merchant's balance and reserve can't
  cover a loss, it's booked to a processor bad-debt account — a real cost
  the pricing model has to cover.

```
auth-time attributes (3DS, EMV, AVS) ──▶ per-dispute liability
common reason code ──▶ auto-assemble evidence ──▶ submit (no human)
merchant chargeback ratio ──▶ reserve sizing / throttle / offboard ; uncovered loss ──▶ processor bad debt
```

### Tradeoffs

- **Pro**: Win rate goes up (evidence is complete and on time) and loss
  exposure goes down (reserves are sized to actual risk, not a flat
  guess).
- **Pro**: Liability modeling means the system stops contesting cases
  it's structurally going to lose and stops debiting the wrong party.
- **Con**: Reason-code rules and liability logic are network-specific,
  numerous, and change — a permanent maintenance surface.
- **Con**: Reserves are a real cost to merchants and a competitive
  pressure point; too conservative loses merchants, too loose loses
  money.

## Tech Choices

- **Refund vs. auth-reversal vs. chargeback** — refund returns settled
  money voluntarily; auth-reversal releases an uncaptured hold (no money
  moved); chargeback is an issuer-forced reversal of settled funds on the
  cardholder's claim, on the network's clock.
- **Dispute state machine** — one persisted state per case; network
  notifications and deadline timers are the events; transitions are
  compare-and-set and append to an event log.
- **Deadline timers (SLA)** — durable timers per network response window;
  on fire, the system submits evidence or concedes automatically. A
  missed timer is an automatic loss.
- **Representment & evidence** — packaging AVS/CVV, 3-DS result, delivery
  proof, and transaction history to contest a chargeback; automated for
  common reason codes.
- **Liability shift** — 3-D Secure and EMV move fraud liability between
  issuer, acquirer, and merchant; computed per dispute from attributes
  stored at auth time.
- **Merchant reserve / clawback** — rolling reserve and underwriting
  limits sized from the merchant's chargeback ratio; uncovered losses hit
  a processor bad-debt account.
- **Chargeback-ratio monitoring** — continuous disputes ÷ transactions
  per merchant, against network thresholds, driving reserve/throttle/
  offboard decisions before fines hit.

## How to Vocalize This in an Interview

Define the three reversals precisely first — refund (voluntary, settled
money back), auth-reversal (release an uncaptured hold, no money moved),
chargeback (issuer forces settled funds back, weeks later, on the
network's deadline clock). Then model the dispute as a state machine whose
events are network notifications and expiring timers, where every stage
books a double-entry ledger transaction and the chargeback stage debits
the merchant — from the next payout or the rolling reserve — because
they've already been funded. Call out deadlines as timer-enforced, not
human-enforced, since a missed evidence window is an automatic loss.
Finish with the mature layer: liability computed from auth-time
attributes like 3-DS and EMV, automated evidence assembly for common
reason codes, and reserves sized from each merchant's chargeback ratio
with uncovered losses booked as processor bad debt. Knowing where the
money physically sits at each stage is the detail that shows you've seen a
real dispute system.
