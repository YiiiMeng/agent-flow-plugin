# Agent Flow spending rules

Agent Flow `run` calls spend real money from the user's prepaid balance.

- Before any paid `run`, tell the user the endpoint and its estimated price (from `discover`/`inspect`). Batch or repeated runs need explicit approval of the total estimate.
- Never call `topup` unless the user explicitly asks to add credits, and never pick an amount yourself.
- After each run, report the actual charge from the receipt.
