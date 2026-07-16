# V1 Spec — Merchant Churn Risk Dashboard

## Merchant type
Generic small-business merchant on a payments/POS platform. Chose this over
SaaS or marketplace seller because it's the most common real-world CX churn
scenario and keeps the signal set concrete (transaction activity, login
activity, support tickets) rather than abstract.

## Data model — multi-snapshot time series
Chose time series over a single flat row per merchant because churn is
fundamentally about *change over time*, not a snapshot. A merchant with low
volume but flat/stable volume is a different (and less urgent) case than one
whose volume just started dropping. A single-row model with precomputed
delta fields would have been faster to build, but would hide that
distinction. Accepted the extra build time as a tradeoff given the 90 min
budget — flagged as a risk to myself going in.

Shape:

```
merchants
  merchant_id
  business_name
  signup_date
  plan_tier

merchant_snapshots
  merchant_id
  snapshot_date            (monthly, Jan–Jun)
  txn_volume
  txn_count
  logged_in (bool)
  support_tickets_opened
  nps_score (nullable)
```

## Sample data
12 merchants x 6 monthly snapshots (Jan–Jun). Split:
- 4 clearly healthy
- 4 clearly at-risk
- 4 ambiguous/edge cases (e.g. volume down but tickets normal; a merchant
  with fewer than 3 snapshots to test the "insufficient data" path)

The edge cases exist specifically to stress-test whether the rule logic is
too blunt — not just whether it catches the obvious cases.

## Churn risk rules (rule-based, not generated)
Chose rule-based over AI-generated recommendations because it's explainable
and verifiable against edge cases — matches the brief's stated priority on
judgment/verification over polish.

A merchant is flagged if signals fire:
1. txn_volume declined in each of the last 2 snapshots vs. the prior one
2. No login recorded in the latest snapshot
3. support_tickets_opened in latest snapshot > 2x trailing 3-month average
4. Fewer than 3 snapshots on record → "insufficient data / monitor" state,
   shown explicitly rather than silently excluded (decided this matters —
   silently dropping merchants with incomplete history is a realistic bug
   and hides risk rather than surfacing it)

Scoring: ≥2 signals fired = "At Risk". Exactly 1 = "Watch". 0 = "Healthy".
New/incomplete merchants are their own "Monitor" state, not folded into
Healthy or At Risk.

## Recommended next step (mapped per signal, not generated)
- Volume decline → "Schedule a check-in call to review recent activity"
- No login → "Send re-engagement email with product tips"
- Ticket spike → "Escalate to support lead for proactive outreach"
- Multiple signals fired → "Priority outreach: assign to CSM this week"

## Open questions going in (to revisit if they turn out wrong)
- Is 2-consecutive-month decline the right threshold, or too sensitive /
  not sensitive enough? Will sanity-check against the synthetic edge cases
  once built.
- Is "≥2 signals = at risk" too blunt a scoring rule? May need to weight
  signals differently if it misclassifies an edge case merchant.
