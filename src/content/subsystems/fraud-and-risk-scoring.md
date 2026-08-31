---
navLabel: "Fraud & Risk"
title: Fraud & Risk Scoring in the Authorization Path
teaser: A stolen card number is being tested against your merchants right now — how do you score every authorization for fraud in a few dozen milliseconds without blocking the approval, and get better every time a chargeback lands?
category: auxiliary
order: 1
techChoices: ["Rules Engine", "Feature Store (online/offline parity)", "Gradient-Boosted / DNN Model", "Latency Budget + Fail-Open", "Velocity Counters", "3-D Secure Step-Up", "Chargeback Feedback Loop"]
---

## Overview

Fraud scoring sits *inside* the authorization path (see Authorization
Flow), and that placement dictates everything: it has a **latency budget
measured in tens of milliseconds** and it must **fail open** — if the
fraud service is down, transactions still get a decision, because a fraud
outage must not become a total outage. Within that budget it has to turn
"this card, this merchant, this amount, right now" into a score, and the
policy layer turns the score into approve / decline / **step-up**
(challenge the cardholder via 3-D Secure).

The interview signal is treating fraud as a **real-time inference problem
with a hard deadline and a feedback loop**, not "add a rules table."
Rules matter, but the model, the feature store, and the loop back from
chargebacks are what make it work at scale.

## What This Subsystem Has To Do

Called synchronously during authorization, before the issuer decision (or
in parallel with it). The job: **compute a fraud/risk score for this
authorization within the latency budget, using both the current request
and historical context (this card's recent activity, this merchant's
baseline, this device); return a decision — approve, decline, or step-up —
and fail open if you can't answer in time.** Then, asynchronously, learn
from the outcome (chargeback or not) weeks later.

- **Static rules only** — a table of `if amount > X and country != home:
  decline`. Fast and explainable, but attackers reverse-engineer the
  thresholds in a day, and it can't weigh 50 weak signals together.
- **Model only** — a black-box score with a cutoff. Catches subtle
  combinations rules miss, but you can't encode a hard legal/business
  constraint ("always block this sanctioned BIN"), and a bad model version
  has no guardrail.
- **Rules + model + policy** — cheap deterministic rules for hard
  constraints and obvious cases, a model for the ambiguous middle, and a
  policy layer that combines score + rules + context into
  approve/decline/step-up. This is the design.

```
auth request ──▶ [feature fetch ‖ rules] ──▶ model score ──▶ policy ──▶ approve / decline / step-up
                        (all inside ~50ms; miss the budget ⇒ fail open)
```

## API Design

Internal, synchronous, one call per authorization:

```
POST /risk/score            (timeout: 50ms, on timeout caller proceeds without it)
  Body: {
    auth_id, card_fingerprint, merchant_id, mcc,
    amount_minor, currency, entry_mode: "contactless" | "ecommerce" | "keyed",
    device_id?, ip?, billing_zip?, is_3ds: false
  }
  -> 200 {
       score: 0.87,                       // 0..1 P(fraud)
       decision: "step_up",               // "approve" | "decline" | "step_up"
       reasons: ["velocity_card_1h=9", "new_device", "amount_p99_for_mcc"],
       model_version: "fraud-2026.07"
     }

POST /risk/outcome          (async, days–weeks later)
  Body: { auth_id, label: "chargeback_fraud" | "legit" | "chargeback_nonfraud", at }
```

`reasons` is not decoration — declines have to be explainable to
merchants, cardholders, and regulators, so the top contributing features
travel with the score. `/risk/outcome` is the loop: every dispute and
every clean transaction becomes a training label.

## Database Schema

```sql
-- precomputed / incrementally-maintained features, keyed for O(1) lookup
CREATE TABLE feature_store_online (
  entity_type   TEXT NOT NULL,           -- 'card' | 'merchant' | 'device' | 'ip'
  entity_id     TEXT NOT NULL,
  features      JSONB NOT NULL,           -- {"txn_count_1h": 9, "amount_sum_24h": 41200, "distinct_mcc_7d": 5, ...}
  updated_at    TIMESTAMPTZ NOT NULL,
  PRIMARY KEY (entity_type, entity_id)
);

-- fast sliding-window counters (usually Redis; shown as a table for clarity)
CREATE TABLE velocity_counters (
  key           TEXT PRIMARY KEY,        -- 'card:<fp>:auth:1h'
  count         BIGINT NOT NULL,
  window_start  TIMESTAMPTZ NOT NULL
);

CREATE TABLE risk_decisions (
  auth_id       UUID PRIMARY KEY,
  score         REAL NOT NULL,
  decision      TEXT NOT NULL,
  reasons       JSONB NOT NULL,
  model_version TEXT NOT NULL,
  features_snapshot JSONB NOT NULL,       -- exact inputs, for training + audit + dispute evidence
  scored_at     TIMESTAMPTZ NOT NULL
);

CREATE TABLE fraud_labels (
  auth_id       UUID PRIMARY KEY,
  label         TEXT NOT NULL,           -- 'chargeback_fraud' | 'legit' | 'chargeback_nonfraud'
  labeled_at    TIMESTAMPTZ NOT NULL
);
```

Storing `features_snapshot` at decision time is what makes training
honest: you train on exactly what the model saw in production, not on
values recomputed later (which leak the future).

## Basic Approach — A Synchronous Rules Table

### How it works

A list of rules evaluated in order during auth: amount ceilings, country
mismatch, a blocklist of BINs/cards, a simple "more than N auths in an
hour" check via a counter. First matching `decline` rule wins; otherwise
approve.

```
for rule in rules: if rule.matches(txn): return rule.action
return approve
```

### Tradeoffs

- **Pro**: Fast, fully explainable, trivial to add an emergency rule when
  an attack is in progress.
- **Pro**: Perfect for hard constraints — sanctioned BINs, known-
  compromised card ranges, "this merchant is under attack, tighten now."
- **Con**: Thresholds are guessable and static; fraudsters test just under
  them. Can't combine many weak signals ("slightly odd amount + new
  device + unusual hour + foreign IP" = each fine alone, damning
  together).
- **Con**: Rule sprawl — hundreds of hand-tuned rules interact in ways
  nobody fully understands, and every one is a false-positive risk.

## Scaled Approach — Feature Store + Model + Policy, Under a Latency Budget

### How it works

- **Feature store with online/offline parity.** A streaming job consumes
  the authorization event stream and maintains features per card /
  merchant / device / IP — counts and sums over sliding windows, ratios
  against the entity's own baseline, first-seen timestamps. The **online**
  store serves them by key in ~1–5 ms; the **offline** store holds the
  same definitions for training, so a feature means the same thing in
  both places (parity bugs here are the #1 cause of "great offline,
  terrible in prod").
- **Model.** A gradient-boosted tree (or a compact DNN) scoring `P(fraud)`
  from the request features plus fetched features. It runs in a few ms on
  CPU; the version id is recorded with every decision.
- **Latency budget + fail-open.** The whole call is bounded (say 50 ms).
  Feature fetch and rule evaluation run concurrently; if the model or
  store misses the deadline, the caller proceeds on rules alone (or a
  cached prior score) and logs a degraded decision. Fraud is a cost
  center; a fraud outage taking down all approvals is a catastrophe.
- **Policy layer.** Combines score bands + hard rules + context into the
  action. High score → decline. Ambiguous middle → **step-up**: return a
  3-D Secure challenge so the issuer authenticates the cardholder; if they
  pass, liability also shifts to the issuer. Low score → approve.

```
event stream ──▶ streaming features ──▶ online store (by key, ~1ms)
auth ──▶ fetch features ‖ rules ──▶ model(P_fraud) ──▶ policy(score, rules, context)
     ──▶ approve / decline / 3DS step-up      [budget blown ⇒ rules-only, logged]
```

### Tradeoffs

- **Pro**: Weighs dozens of signals jointly, adapts as the feature
  distributions shift, and keeps rules for the things that must be
  deterministic.
- **Pro**: Step-up instead of decline recovers revenue on ambiguous
  transactions *and* shifts fraud liability to the issuer when the
  challenge passes.
- **Con**: A feature store with true online/offline parity is real
  infrastructure; skew between the two silently degrades production
  accuracy.
- **Con**: Model decisions need a reason-code path for compliance, and a
  fast rollback lever for when a new model version misbehaves.

## Advanced Approach — Asynchronous Deep Models + a Closed Feedback Loop

### How it works

The synchronous score is deliberately a fast approximation. Two
asynchronous layers wrap it:

- **Post-auth deep scoring.** Right after authorization, a heavier
  model — sequence models over the card's transaction history, graph
  features linking cards/devices/merchants that share attributes — rescores
  the transaction off the critical path. A now-high score can trigger a
  **hold on capture** (the money hasn't moved yet — see Clearing &
  Settlement), a step-up on the *next* transaction, or an account review,
  even though the auth already returned.
- **Closed feedback loop.** Chargebacks and disputes (see Disputes &
  Chargebacks) arrive weeks later as `fraud`/`non-fraud` labels; clean
  transactions are labels too. These join the stored `features_snapshot`
  rows to form the training set. Models retrain on a schedule, are
  evaluated on a holdout and via **shadow scoring** (new model scores live
  traffic without acting) before promotion, and roll out behind a flag
  with instant rollback. Fraud is adversarial — a static model decays in
  weeks — so the loop is the product, not a nice-to-have.
- **Feedback also tunes rules and thresholds**: rising false-positive
  rate on a rule flags it for review; a spike in a feature's fraud
  correlation can auto-tighten a threshold within guardrails.

```
auth (fast score) ──▶ decision
      └─async─▶ deep model rescoring ──▶ hold capture / review / step-up next time
disputes + clean txns ──▶ labels ⋈ features_snapshot ──▶ retrain ──▶ shadow ──▶ flagged rollout
```

### Tradeoffs

- **Pro**: Expensive models and graph/sequence signals are used without
  spending the auth latency budget; the system keeps up with new fraud
  patterns because the loop feeds it fresh labels continuously.
- **Pro**: Acting post-auth (hold the capture) catches fraud that the
  fast score missed while the money is still recoverable.
- **Con**: Label latency — a chargeback can take 30–90 days — so the loop
  is always training on a somewhat stale picture, and fast-moving attacks
  still need a rules response in the interim.
- **Con**: A lot of ML ops surface: shadow deployments, drift monitoring,
  reason-code stability across versions, and guarding against a feedback
  loop that amplifies its own past mistakes.

## Tech Choices

- **Rules engine** — deterministic, explainable, instantly editable;
  owns hard constraints (sanctioned BINs, compromised ranges) and
  emergency response during a live attack.
- **Feature store with online/offline parity** — sliding-window counts,
  ratios, and first-seen features per card/merchant/device/IP, served by
  key in ~1 ms online and defined identically offline for training.
- **Gradient-boosted / compact DNN model** — scores `P(fraud)` from
  combined request + fetched features in a few ms; version recorded per
  decision.
- **Latency budget + fail-open** — bounded (~50 ms) call; on timeout the
  caller decides on rules alone. A fraud outage must never block
  approvals.
- **Velocity counters** — fast sliding-window counters (Redis) for
  "N auths per card per hour" style signals.
- **3-D Secure step-up** — challenge the cardholder for ambiguous
  transactions; a pass recovers the sale and shifts fraud liability to
  the issuer.
- **Chargeback feedback loop** — disputes + clean transactions become
  labels joined to stored feature snapshots; scheduled retrain → shadow →
  flagged rollout with instant rollback.

## How to Vocalize This in an Interview

Lead with the two constraints that define the problem: it runs inside the
auth path so it has a ~50 ms budget, and it must fail open because a
fraud outage can't become an approvals outage. Then the shape: hard rules
for deterministic constraints and live-attack response, a model for the
ambiguous middle, a policy layer that outputs approve / decline / 3-D
Secure step-up — and step-up is worth calling out because it both saves
the sale and moves liability to the issuer. Explain the feature store and
why online/offline parity matters (skew is why models look great offline
and fail live). Finish with the loop: chargebacks come back as labels
weeks later, join the feature snapshot you stored at decision time,
retrain, shadow-score, roll out behind a flag. "Adversarial problem, so
the feedback loop is the system" is the sentence that lands it.
