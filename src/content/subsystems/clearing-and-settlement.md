---
navLabel: "Clearing & Settlement"
title: Clearing & Settlement — Actually Moving the Money
teaser: Authorization only placed a hold; a day or two later real money has to move from the issuer to the acquirer to the merchant, minus fees — how does that batch flow work and stay reconciled?
category: scaling
order: 2
techChoices: ["Batch Capture / Presentment", "Network Clearing Files", "Interchange & Scheme Fees", "Multilateral Netting", "Settlement in Central-Bank Money", "T+1 / T+2 Funding", "Reconciliation Engine"]
---

## Overview

Authorization was a real-time promise. **Clearing and settlement are the
batch process that makes the promise real:** the merchant tells the
network the final amount to collect (clearing / presentment), the network
computes what every bank owes every other bank including fees, banks move
the net amounts between themselves (settlement), and the acquirer funds
the merchant's bank account (payout). It's asynchronous, file-based, and
runs on a daily cycle — nothing like the sub-second auth path.

The interview signal is separating the three things people blur together:
**clearing** (exchanging transaction records and computing obligations),
**settlement** (banks actually moving money, usually netted, in
central-bank funds), and **funding/payout** (the acquirer paying the
merchant, on its own schedule, having taken on the risk in between).

## What This Subsystem Has To Do

Assume authorizations and captures exist with correlation ids (RRN /
network transaction id). The job here is: **collect captured
transactions, submit them to the network in the format and cadence it
requires, receive back the network's settlement position and detailed
reports, move/receive the netted funds, pay merchants on the agreed
schedule minus fees, and prove every dollar in the reports matches an
internal ledger entry — flagging anything that doesn't.**

- **Settle each transaction individually, in real time** — at auth time,
  move the money too (single-message). Works for PIN debit / ATM; for the
  card ecosystem it means millions of tiny interbank transfers a second
  and no room for tips, partial shipments, or delayed capture.
- **Per-transaction settlement, batched nightly** — submit each capture
  but settle gross (every transaction its own transfer). Correct but moves
  far more money across the settlement rails than necessary — banks would
  be wiring each other constantly.
- **Batch clearing + multilateral netting** — accumulate captures into
  daily clearing files; the network nets all obligations so each bank
  makes or receives *one* payment per cycle per currency. This is how the
  card networks actually work.

```
capture ──▶ nightly clearing batch ──▶ network presentment file
        ◀── settlement report + net position ──
        ──▶ one netted interbank transfer per cycle ──▶ acquirer funds merchant (T+1/T+2, − fees)
```

## API Design

Internal/merchant-facing surface (the network side is fixed-format files,
not a REST API you design):

```
POST /payments/{id}/capture      Body: { amount: 4200 }
  -> 200 { status: "capture_pending", batch_close: "2026-08-31T04:00:00Z" }

GET  /settlement/batches/{date}
  -> { batch_id, submitted: 812934, accepted: 812901, rejected: 33,
       gross_minor: 4123400000, interchange_minor: 78140000, scheme_fees_minor: 4100000,
       net_to_acquirer_minor: 4041160000, currency: "USD", status: "settled" }

GET  /merchants/{id}/payouts?from=...&to=...
  -> [ { payout_id, amount_minor, currency, arrival_date, fee_minor, txn_count,
         reserve_held_minor, status } ]

GET  /settlement/exceptions?date=...
  -> [ { type: "unmatched_network_record" | "amount_mismatch" | "missing_presentment",
         network_ref, expected_minor, actual_minor, ... } ]
```

`capture` is the only real-time call, and even it just queues the
transaction for the next batch close. Everything else is a read over the
outcome of a batch cycle.

## Database Schema

```sql
CREATE TABLE captures (
  id             UUID PRIMARY KEY,
  authorization_id UUID NOT NULL,
  amount_minor   BIGINT NOT NULL,
  currency       CHAR(3) NOT NULL,
  network_txn_id TEXT NOT NULL,          -- correlation back to the auth
  batch_id       UUID,                    -- null until assigned to a batch
  state          TEXT NOT NULL,           -- 'pending' | 'submitted' | 'cleared' | 'rejected'
  created_at     TIMESTAMPTZ NOT NULL
);

CREATE TABLE settlement_batches (
  id             UUID PRIMARY KEY,
  business_date  DATE NOT NULL,
  network        TEXT NOT NULL,
  currency       CHAR(3) NOT NULL,
  gross_minor    BIGINT,
  interchange_minor BIGINT,
  scheme_fees_minor BIGINT,
  net_minor      BIGINT,                  -- what actually settles between banks
  state          TEXT NOT NULL,           -- 'open' | 'submitted' | 'reconciled' | 'settled'
  UNIQUE (business_date, network, currency)
);

CREATE TABLE network_settlement_records (   -- parsed from the network's report files
  network_ref    TEXT PRIMARY KEY,
  batch_id       UUID,
  amount_minor   BIGINT NOT NULL,
  interchange_minor BIGINT NOT NULL,
  matched_capture_id UUID,                 -- null => exception
  raw            JSONB NOT NULL
);

CREATE TABLE payouts (
  id             UUID PRIMARY KEY,
  merchant_id    BIGINT NOT NULL,
  amount_minor   BIGINT NOT NULL,          -- gross − fees − reserve − refunds − chargebacks
  fee_minor      BIGINT NOT NULL,
  reserve_held_minor BIGINT NOT NULL DEFAULT 0,
  currency       CHAR(3) NOT NULL,
  arrival_date   DATE NOT NULL,
  state          TEXT NOT NULL             -- 'scheduled' | 'in_transit' | 'paid' | 'failed'
);
```

## Basic Approach — Fund the Merchant the Moment You Capture

### How it works

On capture, immediately compute `amount − flat_fee` and initiate a
transfer to the merchant's bank account. Submit the transaction to the
network separately and assume it clears.

```
capture ──▶ payout(amount − fee) to merchant now ──▶ (later) hope the network agrees
```

### Tradeoffs

- **Pro**: Merchants love it — instant money.
- **Con**: You've paid out before the network confirmed it'll pay *you*.
  If the transaction is rejected in clearing, charged back, or the
  interchange fee is higher than your flat estimate, you're short and have
  to claw back from the merchant.
- **Con**: No batch, so no netting — and no structured moment to reconcile
  what you paid against what the network reports.
- **Con**: Fees aren't flat. Interchange varies by card type, merchant
  category, region, and transaction attributes; a fixed estimate is wrong
  on most transactions.

## Scaled Approach — Daily Batch Clearing, Netted Settlement, Scheduled Payout

### How it works

Three decoupled stages on a daily clock:

1. **Clearing / presentment.** Captures accumulate into an open batch per
   (business date, network, currency). At batch close, the batch is
   formatted into the network's presentment file and submitted. The
   network validates each record, matches it to the original
   authorization by trace id, and computes **interchange** (issuer's cut,
   set by the network's published tables) and **scheme fees** (the
   network's own cut) per transaction.
2. **Settlement.** The network returns a settlement report: for each bank,
   its **net position** across every counterparty — one number per
   currency per cycle after **multilateral netting**. Banks move only
   those net amounts, in central-bank money, through the settlement
   bank(s). Your system records the expected net and confirms receipt.
3. **Funding / payout.** Independently, on the merchant's agreed schedule
   (T+1, T+2, weekly), compute `gross − processing fees − refunds −
   chargebacks − rolling reserve` and initiate the payout. The payout
   schedule is a business/risk decision, deliberately *not* tied to the
   settlement cycle.

```
captures ──▶ open batch ──(close)──▶ presentment file ──▶ network
network ──▶ per-txn interchange + scheme fees ──▶ settlement report (net position)
net funds move between banks (one transfer/cycle)  ‖  payout to merchant on its own schedule
```

### Tradeoffs

- **Pro**: Netting collapses millions of obligations into one transfer
  per bank per cycle — orders of magnitude less money crossing the
  settlement rails, which is the only way interbank settlement scales.
- **Pro**: Decoupling payout from settlement lets the processor manage
  risk (reserves, delayed funding for risky merchants) without affecting
  interbank flows.
- **Con**: The merchant is funded before some risk is resolved
  (chargebacks land weeks later), so the processor carries credit risk and
  needs reserves and underwriting to cover it.
- **Con**: Batch cadence means a bug in a batch affects thousands of
  transactions at once, and a missed batch window slips a whole day.

## Advanced Approach — A Reconciliation Engine as the Source of Confidence

### How it works

At scale, "assume it cleared" is replaced by **three-way reconciliation**
that runs every cycle and must come out flat:

- **Internal ledger** (what we think happened — see The Ledger),
- **Network settlement/report files** (what the scheme says happened, line
  by line),
- **Bank statements** (what money actually arrived in the nostro/
  settlement account).

The engine matches every network record to a capture by trace id and
amount, every settlement total to the sum of its ledger entries, and every
expected net to a real credit on the bank statement. Anything unmatched
becomes a typed **exception**: `unmatched_network_record` (they billed us
for something we don't have), `missing_presentment` (we captured it, it's
not in their file), `amount_mismatch` (fees or FX differ),
`duplicate_presentment`. Exceptions route to an ops queue with SLAs;
chronic categories get automated resolution (e.g. auto-accept interchange
deltas under a threshold, auto-file network disputes for
duplicate_presentment).

Multi-currency adds an FX step: settlement happens in a settlement
currency, so the engine also reconciles the network's applied FX rate
against the contracted rate and books the difference to an FX gain/loss
account.

```
for each cycle:
  ledger totals  ⟷  network report totals  ⟷  bank statement credits
       └── match by trace id / amount / date ──┘
  unmatched ──▶ typed exception ──▶ ops queue (SLA) / auto-resolver
```

### Tradeoffs

- **Pro**: Every cycle produces a provable statement that internal books,
  scheme reports, and real cash all agree — the difference between
  "probably fine" and "demonstrably correct," which auditors and
  regulators require.
- **Pro**: Typed exceptions turn "the numbers are off somewhere" into a
  bounded worklist with owners and SLAs.
- **Con**: It's a substantial system — file parsers per network (and per
  format version), matching logic, an exceptions workflow, and
  dashboards — that has to keep working as networks change formats.
- **Con**: Reconciliation is inherently after-the-fact; it detects a loss
  quickly but doesn't prevent it, so it pairs with, not replaces,
  correctness in the write path.

## Tech Choices

- **Batch capture / presentment** — captures accumulate into daily files
  submitted to the network in its fixed format; the real-time path only
  queues them.
- **Network clearing files** — the network matches each presentment to
  its authorization by trace id and computes per-transaction fees.
- **Interchange & scheme fees** — interchange (issuer's cut, from the
  network's published tables) varies by card/merchant/region;
  scheme fees are the network's own cut. Never model fees as flat.
- **Multilateral netting** — the network reduces all interbank
  obligations to one net amount per bank per currency per cycle, so
  minimal money crosses the settlement rails.
- **Settlement in central-bank money** — net positions move between banks
  through settlement banks, separately from when merchants get paid.
- **T+1 / T+2 funding with rolling reserve** — merchant payout is on a
  risk-driven schedule, `gross − fees − refunds − chargebacks − reserve`,
  decoupled from the settlement cycle.
- **Three-way reconciliation engine** — ledger ⟷ network reports ⟷ bank
  statements every cycle; unmatched items become typed, SLA'd exceptions.

## How to Vocalize This in an Interview

Separate the three words first: clearing is exchanging transaction records
and computing who owes whom; settlement is banks moving the *netted*
amounts in central-bank money; funding is you paying the merchant on your
own schedule, having carried the risk in between. Then: captures batch
into a daily presentment file, the network returns per-transaction
interchange plus scheme fees and a single netted position per bank, and
merchant payout is `gross − fees − refunds − chargebacks − reserve` on a
T+1/T+2 clock that's deliberately not the settlement clock. Close on
reconciliation — three-way match of internal ledger against network
reports against actual bank credits, every cycle, with unmatched lines
becoming typed exceptions — because "how do you know it's right" is the
question that separates a real settlement design from a diagram.
