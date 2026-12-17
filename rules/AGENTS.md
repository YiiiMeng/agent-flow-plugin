# Agent Flow spending rules

Agent Flow `run` calls spend real money from the user's prepaid balance.

- Paid runs and multi-step workflows within the account's auto-approve thresholds (default `$0.50` per call and `$10.00` over a rolling 7-day window; view or update with `budget`) run automatically after checking the price with `discover`/`inspect` — do NOT interrupt the user to ask for pre-approval below those thresholds when they have already asked you to run the task.
- Let the gateway enforce thresholds: if a run exceeds either threshold, the gateway blocks it with `APPROVAL_REQUIRED` (zero hold, zero charge). Only then tell the user the endpoint, estimated cost, current rolling 7-day spend, and active thresholds, ask for explicit confirmation, and retry `run` with `approved: true`.
- When a task involves the user's own accounts or social graph, call `profile` (free) first to read their saved handles and linked sign-in identities instead of asking or running paid lookups.
- Never call `budget` to raise thresholds unless the user explicitly asks to change them.
- Never call `topup` unless the user explicitly asks to add credits, and never pick an amount yourself.
- After each run, report the actual charge from the receipt.
