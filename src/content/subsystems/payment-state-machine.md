---
navLabel: "Idempotency & State"
title: Idempotency & the Payment State Machine
teaser: A client sends a charge request, the response times out, the client retries — how do you guarantee the customer is charged exactly once, across retries, crashes, and duplicate network messages?
category: data-flow
order: 2
techChoices: ["Idempotency Key", "Dedup Store (key → response)", "Payment Intent State Machine", "Outbox Pattern", "Exactly-Once via Fencing", "Network Advice / Reversal Messages"]
---

## Overview

Money makes at-least-once delivery unacceptable and at-most-once
impossible. Every hop in a payment — client to API, API to network,
network to issuer — can time out *after* the work was done but *before*
the acknowledgment came back, and the only safe reaction to "I don't know
if that worked" is to retry. So the system has to be built so that a retry
is free: **the second, third, and tenth identical request produce the same
outcome and the same response as the first, and the customer's card is
touched once.** That property is idempotency, and the structure that
enforces it is a per-payment **state machine** with legal transitions, not
a pile of boolean flags.

The interview signal here is recognizing that "exactly-once" is not a
delivery guarantee you can buy — it's *at-least-once delivery + idempotent
processing*, and saying that sentence out loud.

## What This Subsystem Has To Guarantee

Assume the authorization mechanics of the previous section work. The
question here is: **across arbitrary retries and partial failures at every
layer, a `pay` request results in exactly one authorization, one capture,
and one ledger effect — and a caller who retries always gets a coherent
answer, never a second charge.**

- **No dedup — trust the caller** — assume clients only send a request
  once. Every real integration retries on timeout, so this guarantees
  duplicate charges the first time a network blips.
- **Dedup on a natural key** — treat `(merchant_id, amount, card, ~time
  window)` as "the same payment." Catches accidental double-clicks but
  wrongly merges two legitimately identical purchases (two $5 coffees a
  minute apart) and misses retries that differ trivially.
- **Client-supplied idempotency key** — the caller generates a unique key
  per *logical* operation and sends it on every retry of that operation.
  The server stores `key → (status, response)` and replays the stored
  response for any repeat. This is the mechanism Stripe/Adyen/PayPal all
  expose, and it's the answer.

```
First request  (key=K) ──▶ no row for K ──▶ do the work ──▶ store K → response ──▶ return it
Retry          (key=K) ──▶ row for K exists ──▶ return stored response, do nothing
Retry mid-flight (key=K) ──▶ row for K is "in progress" ──▶ 409 / wait, never a second charge
```

## API Design

```
POST /payments
  Headers: Idempotency-Key: 5f3b...-per-logical-charge
  Body: { amount, currency, payment_method, ... }

  -> 201 { id, status: "authorized", ... }           // first time
  -> 201 { id, status: "authorized", ... }           // any retry: byte-identical replay
  -> 409 { error: "idempotency_key_in_use" }         // concurrent retry, original still running
  -> 422 { error: "idempotency_key_reused_with_different_params" }

GET /payments/{id}    -> { status, amount, transitions: [ ... ] }   // current state + history
```

Two rules make the header trustworthy. **Same key + different body = hard
error**, not a silent replay — otherwise a client bug quietly drops the
second, different charge. And keys **expire** (24h is typical): they cover
retry storms, not "don't charge this customer again next week" — that's
the caller's job with a fresh key.

## Database Schema

```sql
CREATE TABLE idempotency_keys (
  key             TEXT NOT NULL,
  merchant_id     BIGINT NOT NULL,
  request_hash    TEXT NOT NULL,          -- hash of method+path+body; mismatch => 422
  state           TEXT NOT NULL,          -- 'in_progress' | 'completed'
  response_code   INT,
  response_body   JSONB,
  payment_id      UUID,
  locked_at       TIMESTAMPTZ,            -- fence for the in-flight worker
  created_at      TIMESTAMPTZ NOT NULL,
  expires_at      TIMESTAMPTZ NOT NULL,
  PRIMARY KEY (merchant_id, key)
);

CREATE TABLE payments (
  id           UUID PRIMARY KEY,
  state        TEXT NOT NULL,   -- see state machine below
  amount_minor BIGINT NOT NULL,
  currency     CHAR(3) NOT NULL,
  auth_id      UUID,
  updated_at   TIMESTAMPTZ NOT NULL,
  version      BIGINT NOT NULL  -- optimistic-concurrency / fencing token
);

CREATE TABLE payment_transitions (   -- append-only audit of every state change
  payment_id  UUID NOT NULL,
  from_state  TEXT,
  to_state    TEXT NOT NULL,
  reason      TEXT,
  at          TIMESTAMPTZ NOT NULL,
  PRIMARY KEY (payment_id, at)
);
```

Inserting the idempotency row with `state='in_progress'` via a unique
constraint is itself the lock: whichever request wins the `INSERT` does
the work; every other concurrent retry gets a duplicate-key error and
falls through to "read the existing row."

## The State Machine

Every payment is exactly one state, and only these transitions are legal.
An event that doesn't match a legal transition from the current state is
ignored (if it's a duplicate) or rejected (if it's genuinely illegal) —
never applied blindly.

```
                ┌────────────┐
   create ─────▶│  created   │
                └─────┬──────┘
                      │ authorize
              ┌───────▼────────┐  decline   ┌───────────┐
              │  authorized    ├───────────▶│ declined  │  (terminal)
              └───┬────────┬───┘            └───────────┘
        capture   │        │  void/expire
              ┌───▼────┐ ┌─▼────────┐
              │captured│ │ voided   │  (terminal)
              └───┬────┘ └──────────┘
        refund    │
              ┌───▼──────────┐
              │  refunded    │  (partial refunds loop here)
              └──────────────┘
```

## Basic Approach — A Boolean `charged` Flag

### How it works

The `payments` row has a `charged BOOLEAN`. Before charging, `SELECT
charged`; if false, charge and set it true.

```
if not payment.charged:  charge();  payment.charged = true
```

### Tradeoffs

- **Pro**: One column, easy to read.
- **Con**: The check and the set aren't atomic — two concurrent retries
  both read `false` and both charge. The classic race.
- **Con**: Booleans don't compose. Add "authorized but not captured,"
  "partially refunded," "void in progress" and you get a lattice of flags
  with illegal combinations no one enforces (`charged=true,
  authorized=false`).
- **Con**: No record of *how* it got to a state — no audit trail, which a
  financial system can't skip.

## Scaled Approach — Idempotency Key + Persisted State Machine

### How it works

Two moving parts working together:

1. **Ingress dedup.** On every `POST /payments`, atomically `INSERT` the
   idempotency row (`state='in_progress'`, `request_hash`). Unique-key
   violation ⇒ a retry: if the existing row is `completed`, replay
   `response_body` verbatim; if still `in_progress`, return `409` (caller
   retries with backoff). Request-hash mismatch ⇒ `422`.
2. **State transitions.** The worker drives the payment through the state
   machine. Each transition is a conditional write — `UPDATE payments SET
   state=:next, version=version+1 WHERE id=:id AND state=:expected AND
   version=:v` — so a duplicated internal event (network resends an
   approval advice, a queue redelivers a capture) that would repeat a
   transition simply affects zero rows and is a no-op. Every applied
   transition appends to `payment_transitions`.

On completion the worker writes the response into the idempotency row and
flips it to `completed` in the *same* transaction that commits the state
change, so a crash between "charged" and "recorded" is impossible.

```
POST (key K) ──▶ INSERT idem row (unique) ──▶ [won] run state machine ──▶ same txn: payment state + idem row=completed
             └▶ [lost / dup] read idem row ──▶ completed? replay : 409
```

### Tradeoffs

- **Pro**: Duplicate *anything* — client retry, queue redelivery,
  network advice resend — is absorbed: ingress dedup catches external
  repeats, conditional transitions catch internal ones.
- **Pro**: State + transition log gives an exact, queryable history of
  every payment, which doubles as the audit trail and the debugging tool.
- **Con**: Every internal event handler must be written as "conditional
  transition from expected state," not "just do the thing" — a discipline
  the whole team has to hold.
- **Con**: The `in_progress` → `409` window needs a timeout/janitor: if
  the original worker died, something has to reset a stuck key so the
  caller's retry can proceed (with a fencing check so the zombie original
  can't also finish).

## Advanced Approach — Cross-System Exactly-Once with Outbox + Reversals

### How it works

The hard part isn't your own database — it's that a payment spans systems
you can't put in one transaction: your DB, the card network, the ledger,
downstream webhooks. Two patterns close the gaps:

- **Transactional outbox.** The state transition and an `outbox` row
  ("emit `payment.captured`") commit in the *same* local transaction. A
  separate relay publishes outbox rows to the network/queue/webhooks
  *at least once*, marking them sent. Consumers dedupe on the event id.
  No lost events, no phantom events, without a distributed transaction.
- **Reversals for the leg you can't take back.** If you send an
  authorization to the network and never get a response, you don't know
  if a hold was placed. You send a **reversal** (ISO 8583 `0400` /
  network "auth reversal") referencing the original trace id; the issuer
  releases the hold if it exists and no-ops if it doesn't. Reversal is
  itself idempotent by trace id. The same idea covers a timed-out
  capture (send it again — the network dedupes on RRN) and a timed-out
  refund.

A **fencing token** (the `version` column, or a monotonic lease id)
travels with every external call so a delayed message from a previously
stuck worker is recognized as stale and dropped by the receiver.

```
capture txn ──┬─▶ payments.state = captured
              └─▶ outbox += {id, "payment.captured"}      (same commit)
relay ──▶ publish outbox (≥1x) ──▶ consumers dedupe on id
timeout on auth ──▶ send reversal(trace_id) ──▶ issuer releases hold or no-ops
```

### Tradeoffs

- **Pro**: Every cross-system effect is either idempotent by a shared id
  or reversible by a trace id, so "I don't know if it worked" always has a
  safe, automatic resolution.
- **Pro**: The outbox makes "state changed" and "the world was told"
  atomic without 2-phase commit — the pattern that actually ships.
- **Con**: More infrastructure: an outbox table, a reliable relay, a
  reversal path for every irreversible call, and consumers that all
  dedupe correctly.
- **Con**: End-to-end it's *eventually* exactly-once, not instantly — a
  webhook might land seconds late, and callers must not treat "no webhook
  yet" as "it failed."

## Tech Choices

- **Idempotency key** — caller-generated, one per logical operation, sent
  on every retry; server stores `key → response` and replays it. Keys
  expire after ~24h; same key + different body is a hard error.
- **Dedup store** — the `idempotency_keys` table; the unique-constraint
  `INSERT` doubles as the mutual-exclusion lock for concurrent retries.
- **Payment intent state machine** — one explicit state per payment with
  a fixed set of legal transitions and an append-only transition log;
  replaces an unenforceable lattice of booleans.
- **Conditional (compare-and-set) transitions** — `UPDATE ... WHERE
  state = :expected AND version = :v`; a repeated internal event affects
  zero rows and is a safe no-op.
- **Transactional outbox** — state change and "event to emit" commit
  together; a relay publishes at-least-once and consumers dedupe on
  event id. Avoids distributed transactions.
- **Network reversal / advice messages** — the idempotent-by-trace-id
  undo for an auth, capture, or refund whose response was lost.
- **Fencing token** — a monotonic version/lease carried on external
  calls so a delayed message from a stale worker is detected and dropped.

## How to Vocalize This in an Interview

Say the definition first: "there's no exactly-once delivery — what we
build is at-least-once delivery plus idempotent processing, and that
combination is exactly-once *effect*." Then: the caller sends an
idempotency key per logical charge; the server does an atomic insert of
that key that both dedupes and locks; the payment is a state machine where
every transition is a compare-and-set so duplicated internal events
no-op; and the transition log is the audit trail for free. Escalate to the
cross-system problem — your DB, the network, the ledger, webhooks can't
share a transaction — and name the two patterns that fix it: a
transactional outbox for events, and trace-id reversals for the auth or
capture whose acknowledgment you never got. Landing "a retry must always
be free" as the design principle is the whole point.
