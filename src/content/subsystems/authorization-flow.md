---
navLabel: "Authorization Flow"
title: Authorization Flow — From Card Tap to Approve or Decline
teaser: A cardholder taps at a terminal and expects a yes/no in under a second — how does that request travel merchant → acquirer → network → issuer and back, holding funds without moving any money yet?
category: data-flow
order: 1
techChoices: ["ISO 8583 / Dual-Message", "Acquirer Gateway", "Card Network Switch", "Issuer Authorization Host", "Auth Hold (open-to-buy)", "Network Tokenization", "Stand-In Processing (STIP)"]
---

## Overview

The single idea underneath this whole design: **authorization moves a
promise, not money.** When a card is tapped, nothing is debited. The
issuer checks that the account is real, not blocked, not obviously
fraudulent, and has enough available credit, then *reserves* that amount
against the account and returns an approval code. Actual money movement
happens hours to days later, in a completely separate flow (see Clearing &
Settlement). Getting a candidate to separate "the account was checked and
funds were reserved" from "the merchant got paid" is the thing that
signals they understand payments rather than picturing one big database
transfer.

The other framing that matters: there are **five parties**, and the
system you're designing is usually one of them (an acquirer/processor or
an issuer processor), talking to the others over a network it doesn't
own.

- **Cardholder** — taps or enters the card.
- **Merchant** — the store; integrates a terminal or a payments API.
- **Acquirer (merchant's bank / processor)** — accepts the merchant's
  transactions, forwards them to the network.
- **Card network (Visa, Mastercard, …)** — the switch in the middle;
  routes the request to the right issuer and enforces the rules.
- **Issuer (cardholder's bank)** — owns the account, makes the actual
  approve/decline decision.

## What "Authorize a Payment" Has To Do

Assume a merchant has already collected card details (via a terminal, or a
hosted field that returns a token — raw PAN never touches the merchant
server; see Tech Choices). The question this subsystem answers is: **given
a card credential, an amount, and a merchant, produce a fast, reliable
approve-or-decline while placing a hold so the same funds can't be spent
twice — and do it correctly even when a downstream hop times out.**

- **Direct issuer lookup, synchronously** — the acquirer holds a copy of
  every account balance and decides locally. Impossible in practice: the
  acquirer doesn't own the accounts, and no one bank sees all cards. This
  is the mental model to explicitly reject out loud.
- **Single-message: authorize and clear in one shot** — approve and move
  money in the same request (this is how ATM/PIN-debit "single-message"
  actually works). Simple, but couples the real-time decision to
  settlement batching and makes partial captures, tips, and delayed
  fulfilment awkward.
- **Dual-message: authorize now, capture later** — the request path only
  places a hold and returns a decision; a separate capture/clearing
  message later tells the network how much to actually move. This is the
  card-present and card-not-present norm, and everything below assumes it.

```
Tap ──▶ Terminal builds auth request ──▶ Acquirer gateway ──▶ Network switch ──▶ Issuer host
      decision ◀── approval code + hold ◀── risk + balance check ◀──┘
```

## API Design

The merchant-facing surface (what an acquirer/processor exposes) is small
and deliberately boring:

```
POST /payments
  Headers: Idempotency-Key: <client-generated uuid>   (see Payment State Machine)
  Body: {
    amount: 4200, currency: "USD",
    payment_method: { token: "tok_..." },   // network token or PSP token, never raw PAN
    capture: false,                         // dual-message: hold only
    merchant_ref: "order_8821"
  }
  -> 201 {
       id: "pay_...", status: "authorized",
       approval_code: "A2F9K1", network: "visa",
       amount_authorized: 4200, expires_at: "..."   // hold expiry
     }
  -> 402 { status: "declined", decline_code: "insufficient_funds", network_advice: "do_not_retry" }

POST /payments/{id}/capture      Body: { amount: 4200 }     // -> triggers clearing
POST /payments/{id}/void         // release the hold before capture
```

Two fields carry most of the design weight. `capture: false` is what makes
this dual-message — the response reserves funds and stops. And
`decline_code` / `network_advice` matter more than they look: the network
tells you *whether a decline is retryable* (`insufficient_funds` might
clear later; `stolen_card` must never be retried), and honoring that is
both a rule-compliance and a fraud concern.

## Database Schema

```sql
-- one row per authorization attempt; the hot write path of the system
CREATE TABLE authorizations (
  id              UUID PRIMARY KEY,
  idempotency_key TEXT NOT NULL,
  merchant_id     BIGINT NOT NULL,
  card_fingerprint TEXT NOT NULL,        -- stable hash of PAN, NOT the PAN
  amount_minor    BIGINT NOT NULL,       -- integer cents; never a float
  currency        CHAR(3) NOT NULL,
  status          TEXT NOT NULL,         -- 'authorized' | 'declined' | 'captured' | 'voided' | 'expired'
  approval_code   TEXT,
  network         TEXT NOT NULL,
  rrn             TEXT,                   -- retrieval reference number, ties auth<->clearing
  network_txn_id  TEXT,                   -- issuer/network trace id for the lifecycle
  hold_expires_at TIMESTAMPTZ,
  created_at      TIMESTAMPTZ NOT NULL,
  UNIQUE (merchant_id, idempotency_key)
);

CREATE INDEX ON authorizations (card_fingerprint, created_at);   -- velocity checks
CREATE INDEX ON authorizations (network_txn_id);                 -- clearing match
```

`amount_minor` is an integer on purpose — money in floating point is a
classic disqualifier. `rrn` / `network_txn_id` are the keys that let a
clearing record days later be matched back to this authorization; without
a stored correlation id, reconciliation becomes guesswork.

## Basic Approach — One Synchronous Call, One Balance Row

### How it works

The auth service receives the request, does a `SELECT balance FROM
accounts WHERE id = ? FOR UPDATE`, checks `balance >= amount`, subtracts
the amount, writes the new balance, returns approved. One database, one
row, one transaction.

```
POST /payments ──▶ BEGIN; SELECT ... FOR UPDATE; UPDATE balance; COMMIT ──▶ approved
```

### Tradeoffs

- **Pro**: Trivially correct for one issuer with one database — the row
  lock makes concurrent taps on the same card serialize cleanly.
- **Con**: Mutating the balance in place destroys the audit trail. You
  can't answer "why is this balance what it is" — which for a regulated
  financial system is not optional (see Ledger & Double-Entry).
- **Con**: `FOR UPDATE` on the account row means every transaction on a
  busy card (or a business account) serializes on one lock — a
  correctness-safe design that falls over under load.
- **Con**: No concept of a *hold* distinct from a *posting*, so an
  authorization that's never captured leaves the balance permanently
  wrong.

## Scaled Approach — Stateless Auth Service + Explicit Holds Against Open-to-Buy

### How it works

Split the decision from the bookkeeping. A pool of **stateless
authorization services** (behind a load balancer, any node can handle any
request) each do the same thing: resolve the token to an account, run risk
scoring within a strict latency budget (see Fraud & Risk Scoring), and
check the amount against **open-to-buy** = credit line − posted balance −
sum of *outstanding holds*. On approval, write an **auth hold** row
(append, not update) and return. The hold has an expiry (typically 7 days
card-not-present, up to 30 for some categories); if capture never comes,
the hold expires and open-to-buy is restored automatically.

Concurrency on a single account is handled by making the "sum of holds"
check a conditional append — an `INSERT ... WHERE (SELECT
coalesce(sum(amount),0) FROM holds WHERE account=? AND state='open') +
:amount <= :open_to_buy` — or by routing all authorizations for one
account through a single per-account partition/queue so they serialize
without a table-wide lock. Per-account sequencing, not a global lock.

```
Auth request ──▶ stateless auth node ──▶ risk score (budgeted) ──▶ open-to-buy = line − posted − Σ holds
             ──▶ append hold row (with expiry) ──▶ approval code
```

### Tradeoffs

- **Pro**: Holds are first-class and append-only — the balance is always
  reconstructable, expired holds self-heal open-to-buy, and a capture
  later just references the hold id.
- **Pro**: Auth nodes hold no state, so throughput scales horizontally;
  the only per-account serialization is the holds check, scoped to one
  account.
- **Con**: Open-to-buy is now derived (line − posted − Σ holds) rather
  than a single number, so every read path has to compute it — usually
  solved with a cached, incrementally-maintained `available_credit` column
  that the ledger updates.
- **Con**: Hold expiry logic is a genuine source of bugs — an issuer that
  expires a hold before the merchant captures ends up with a "late
  presentment" it may be forced to honor with no funds reserved.

## Advanced Approach — Stand-In Processing When the Issuer Is Unreachable

### How it works

The issuer host is a hard dependency with a hard latency ceiling — the
network will time out the request in ~2–5 seconds and the terminal wants
an answer sooner. When the issuer is slow or down, the **network** (or the
issuer's own processor) performs **Stand-In Processing (STIP)**: it
approves or declines *on the issuer's behalf* using a rule set the issuer
pre-registered — approve under $X for cards not on the negative file,
decline everything for flagged BINs, apply simple velocity limits. The
issuer receives an **advice message** describing what was decided and
reconciles it into its own ledger when it comes back up.

For an issuer processor, the symmetric design is a **hot local decision
cache**: recent balances, the negative file (lost/stolen/blocked cards),
and per-card velocity counters replicated close to the network's regional
switch, so a decision can be made even if the core banking system is
briefly unreachable — then reconciled against the authoritative ledger
asynchronously.

```
Issuer host times out ──▶ Network STIP applies issuer's pre-registered rules ──▶ approve/decline
                      ──▶ advice message queued ──▶ issuer reconciles on recovery
```

### Tradeoffs

- **Pro**: A single issuer outage degrades to "conservative automated
  decisions" instead of "every card at every merchant declines" — the
  difference between a blip and headline news.
- **Pro**: The advice-message pattern keeps the authoritative ledger
  eventually correct without blocking the real-time path on it.
- **Con**: STIP decisions are made with stale data, so an issuer can be
  forced to honor an approval it wouldn't have granted — a bounded,
  deliberate risk the issuer accepts by configuring the rules.
- **Con**: Reconciling advice messages is a whole second code path with
  its own edge cases (STIP-approved then real-time-declined the retry,
  duplicate advice, etc.).

## Tech Choices

- **ISO 8583 / dual-message** — the long-standing wire format for
  authorization and clearing messages; dual-message (auth then separate
  clearing) is what decouples the real-time decision from money movement.
- **Acquirer gateway** — terminates merchant connections, normalizes
  terminal/API input into network messages, and enforces per-merchant
  limits before anything hits the network.
- **Card network switch** — routes by BIN to the correct issuer, enforces
  scheme rules, and is the party that runs STIP when an issuer is
  unreachable.
- **Issuer authorization host** — the authoritative approve/decline; owns
  the account, the negative file, and the real open-to-buy.
- **Auth hold / open-to-buy** — the reservation primitive; available
  credit is the line minus posted balance minus outstanding holds, and
  holds expire if never captured.
- **Network tokenization** — the PAN is replaced with a network token
  (Visa VTS / Mastercard MDES) bound to a merchant/device, so a merchant
  breach leaks a scoped, revocable token instead of a live card number;
  keeps most of the system out of PCI scope.
- **Stand-In Processing (STIP)** — network- or processor-side automated
  decisioning on the issuer's behalf during an outage, reconciled later
  via advice messages.

## How to Vocalize This in an Interview

Lead with the framing before any box: "authorization reserves funds and
returns a decision — it does not move money; money moves later in
clearing." Name the five parties and say which one you're building. Walk
the escalation: a single balance row with a row lock is correct but
destroys the audit trail and serializes a hot card; the real design is
stateless auth nodes checking amount against open-to-buy (line − posted −
Σ holds) and appending a hold with an expiry; and the failure mode worth
raising unprompted is "what happens when the issuer is unreachable" — the
answer is Stand-In Processing against pre-registered rules with
after-the-fact advice reconciliation. Mention that raw PAN never reaches
the merchant server — a hosted field or network token does — so most of
the system stays out of PCI scope. That progression is what shows you've
thought about a real payment network, not a wallet-transfer toy.
