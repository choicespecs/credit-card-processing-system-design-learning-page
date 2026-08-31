---
navLabel: "Ledger & Double-Entry"
title: The Ledger — Double-Entry Accounting for Money Movement
teaser: Every authorization, capture, refund, fee, and payout has to be recorded so balances are always provable and always add up — how do you build a ledger that never loses a cent and never lets one go missing?
category: scaling
order: 1
techChoices: ["Double-Entry Journal", "Append-Only / Immutable Entries", "Balances as Derived State", "Account-Partitioned Sequencing", "Integer Minor Units", "Idempotent Posting", "Periodic Balance Snapshots"]
---

## Overview

The ledger is the system of record. Authorization decides yes/no, clearing
moves value between banks, but the ledger is where the business's own view
of every cent lives — and its one non-negotiable invariant is that
**every movement of money is recorded as equal and opposite entries, so
the sum of all entries is always zero.** That's double-entry accounting,
and it's not an accountant's preference — it's the property that makes the
whole system auditable: if the books don't balance, you have a bug, and
you can find it, because every entry names both where value came from and
where it went.

The interview signal is treating balances as **derived, not stored** — a
balance is the sum of an account's entries, and the immutable entries are
the truth. Candidates who reach for `UPDATE accounts SET balance = balance
- 42` are describing something that can't be audited and will eventually
drift.

## What the Ledger Has To Do

Assume payments flow in from the auth/capture path and money movements
arrive from settlement. The question here is: **record every financial
event as a balanced set of entries such that (a) no entry is ever
modified or deleted, (b) any account's balance at any point in time is
reconstructable exactly, and (c) posting the same event twice has no
effect.**

- **Mutable balance column** — one number per account, updated in place.
  Fast to read, impossible to audit: a wrong balance has no explanation
  and no history to replay.
- **Single-entry log** — append a row per transaction (`account X: −42`).
  Better — it's a history — but nothing forces the other side of the
  movement to be recorded, so money can appear or vanish without the books
  noticing.
- **Double-entry journal** — every event is a *transaction* containing two
  or more *entries* that sum to zero, each against a named account, all
  committed atomically. Balances are `SUM(amount)` over an account's
  entries. This is the design.

```
Event: capture $42 on order_8821
Transaction {
  entry(  merchant_receivable : +4200 )
  entry(  network_clearing    : −4200 )
}                              ── sums to 0 ──
```

## API Design

The ledger is an internal service; its surface is deliberately tiny and
write-once.

```
POST /ledger/transactions
  Headers: Idempotency-Key: <event id, e.g. "capture:pay_123">
  Body: {
    reference: "capture:pay_123",
    entries: [
      { account: "merchant:M42:receivable", direction: "debit",  amount: 4200, currency: "USD" },
      { account: "clearing:visa",           direction: "credit", amount: 4200, currency: "USD" }
    ]
  }
  -> 201 { transaction_id, posted_at }
  -> 200 { transaction_id, posted_at }        // idempotent replay of a prior identical post
  -> 422 { error: "entries_do_not_balance", debit_total: 4200, credit_total: 4000 }

GET /ledger/accounts/{account}/balance?as_of=2026-08-31T00:00:00Z
  -> { account, balance_minor: 128400, currency: "USD", through_transaction: "..." }

GET /ledger/accounts/{account}/entries?from=...&to=...        // statement / audit
```

The server **rejects any transaction whose debits ≠ credits** before it
touches storage — the balance check is the point of the whole model.
`as_of` on the balance read is what makes "what did this account hold last
Tuesday" a normal query, not a data-recovery project.

## Database Schema

```sql
CREATE TABLE accounts (
  id           TEXT PRIMARY KEY,          -- 'merchant:M42:receivable', 'clearing:visa', 'fees:income'
  type         TEXT NOT NULL,             -- 'asset' | 'liability' | 'revenue' | 'expense'
  currency     CHAR(3) NOT NULL,
  created_at   TIMESTAMPTZ NOT NULL
);

CREATE TABLE ledger_transactions (
  id           UUID PRIMARY KEY,
  reference    TEXT NOT NULL UNIQUE,      -- idempotency: one post per business event
  posted_at    TIMESTAMPTZ NOT NULL
);

-- the immutable core. no UPDATE, no DELETE, ever.
CREATE TABLE ledger_entries (
  id             BIGINT GENERATED ALWAYS AS IDENTITY,
  transaction_id UUID NOT NULL REFERENCES ledger_transactions(id),
  account_id     TEXT NOT NULL REFERENCES accounts(id),
  amount_minor   BIGINT NOT NULL,         -- signed integer minor units; + = debit, − = credit
  currency       CHAR(3) NOT NULL,
  account_seq    BIGINT NOT NULL,         -- per-account monotonic sequence
  posted_at      TIMESTAMPTZ NOT NULL,
  PRIMARY KEY (account_id, account_seq)
);

-- rolled-up checkpoint so a balance read doesn't scan all history
CREATE TABLE balance_snapshots (
  account_id       TEXT NOT NULL,
  through_seq      BIGINT NOT NULL,
  balance_minor    BIGINT NOT NULL,
  snapshot_at      TIMESTAMPTZ NOT NULL,
  PRIMARY KEY (account_id, through_seq)
);
```

A database `CHECK` or a pre-commit assertion enforces `SUM(amount_minor)
= 0` per `transaction_id`. `reference UNIQUE` is the idempotency guarantee:
the same business event can only ever produce one transaction.

## Basic Approach — Mutable Balance Column

### How it works

`accounts(id, balance_minor)`. Each event does `UPDATE accounts SET
balance_minor = balance_minor - :amt WHERE id = :acct` inside a
transaction, once per side.

```
BEGIN;
  UPDATE accounts SET balance = balance - 4200 WHERE id = 'clearing:visa';
  UPDATE accounts SET balance = balance + 4200 WHERE id = 'merchant:M42:receivable';
COMMIT;
```

### Tradeoffs

- **Pro**: O(1) balance reads; minimal storage.
- **Con**: Zero history. A balance that's wrong (bug, partial failure,
  double-post) can't be explained or corrected with confidence — you don't
  know what it *should* be.
- **Con**: Nothing structurally forces the two `UPDATE`s to both happen or
  to sum to zero; a code path that does one and not the other silently
  breaks the invariant.
- **Con**: Every write to a popular account (a network clearing account
  sees every transaction) contends on one row.

## Scaled Approach — Immutable Double-Entry Journal, Balances Derived

### How it works

Writes only ever `INSERT`. A **transaction** row plus ≥2 **entry** rows,
committed together, rejected unless the entries sum to zero. A balance is
`SELECT SUM(amount_minor) FROM ledger_entries WHERE account_id = ?`. To
keep that read cheap, a background job writes periodic
`balance_snapshots`, and a live balance is `snapshot.balance +
SUM(entries after snapshot.through_seq)` — a bounded scan.

Idempotency is the `reference` unique key: posting `capture:pay_123` twice
inserts once and returns the existing transaction. Because entries are
never updated, a *correction* is a new, explicit **reversing transaction**
(equal and opposite entries, `reference = "reversal:txn_abc"`), so even
mistakes are part of the auditable record.

```
event ──▶ build balanced entry set ──▶ INSERT txn + entries (one commit, Σ=0 enforced)
balance read ──▶ latest snapshot + SUM(entries since snapshot)
correction ──▶ new reversing transaction (never edit the original)
```

### Tradeoffs

- **Pro**: Fully auditable — every cent is traceable to a business event,
  every balance is reproducible at any timestamp, corrections are visible
  rather than destructive.
- **Pro**: The "debits = credits" check is a single structural guard that
  catches a whole class of bugs at write time instead of in a quarterly
  reconciliation.
- **Con**: Balance reads cost more than a column read — mitigated by
  snapshots, but it's real complexity.
- **Con**: Storage grows without bound; entries have to be partitioned and
  archived, and the snapshot job is now infrastructure you operate.

## Advanced Approach — Account-Partitioned Sequencing for Throughput

### How it works

At scale the bottleneck is hot accounts — the `clearing:visa` and
`fees:income` accounts touch nearly every transaction. Two moves:

- **Per-account sequence, not a global one.** Each entry gets an
  `account_seq` that's monotonic *within its account*. Postings to
  *different* accounts don't contend; only postings that share an account
  serialize, and only against each other. Each account (or a hash range of
  accounts) is owned by one partition/shard that assigns its sequence.
- **Split the hot accounts.** A single logical `fees:income` becomes
  `fees:income:00..fees:income:FF` sub-accounts; a posting picks one by
  hash, and the logical balance is the sum across shards. The contention
  divides by the shard count.

A transaction that spans partitions (most do — merchant account in one,
clearing account in another) is committed with a small deterministic
protocol: write all entries as `pending` keyed by `transaction_id`, then
flip to `posted` once every partition has durably accepted its entries;
a coordinator (or the outbox from Idempotency & State) drives it to
completion or reverses it. Reads ignore `pending` entries.

```
txn spanning acct A (shard 3) + acct B (shard 9)
  ──▶ shard 3: INSERT entry pending(seq=A.next)
  ──▶ shard 9: INSERT entry pending(seq=B.next)
  ──▶ all shards acked ──▶ mark transaction posted ──▶ entries count toward balance
```

### Tradeoffs

- **Pro**: Throughput scales with account/shard count instead of being
  capped by the busiest row; independent transactions never wait on each
  other.
- **Pro**: Per-account monotonic sequences make each account's history a
  clean, gap-checkable log — missing `account_seq` = missing entry, caught
  immediately.
- **Con**: Cross-partition transactions need a commit protocol; it's
  simpler than generic 2PC (all participants are your own ledger shards)
  but it's still a coordinator, timeouts, and a reversal path.
- **Con**: Sharding a logical account means every balance read and report
  fans out and sums — and rebalancing shards later is a careful migration.

## Tech Choices

- **Double-entry journal** — every event is a balanced set of entries
  summing to zero; balances always provable, money can't appear or vanish
  unnoticed.
- **Append-only / immutable entries** — no `UPDATE`, no `DELETE`;
  corrections are explicit reversing transactions, so the audit trail is
  complete including mistakes.
- **Balances as derived state** — a balance is `SUM(entries)`, checkpointed
  by periodic snapshots; the entries are the source of truth, not a
  cached number.
- **`reference` idempotency key** — one ledger transaction per business
  event; re-posting is a safe no-op that returns the original.
- **Integer minor units** — all amounts are integer cents/pence; floating
  point money is a correctness bug.
- **Per-account sequencing + hot-account sharding** — monotonic sequence
  within each account, busy accounts split into hashed sub-accounts, so
  contention scales down with shard count.
- **Cross-partition commit (pending → posted)** — multi-shard
  transactions land as `pending` everywhere, then flip to `posted`
  together; a coordinator finishes or reverses.

## How to Vocalize This in an Interview

Start with the invariant: "every money movement is equal-and-opposite
entries that sum to zero, entries are immutable, and a balance is the sum
of an account's entries — not a stored column." Say why: it's the only
structure where a wrong number is explainable and fixable, which a
regulated system requires. Walk it up: naive is `UPDATE balance` and has
no history; the real design is an append-only journal with a debits =
credits check at write time and snapshot rollups for fast reads;
corrections are reversing transactions, never edits. Then raise
throughput: hot accounts like the network clearing account are the
bottleneck, so sequence per-account rather than globally and shard the hot
ones by hash, with a lightweight pending→posted commit for the
transactions that span shards. Mentioning integer minor units and
idempotent posting-by-reference unprompted rounds it out.
