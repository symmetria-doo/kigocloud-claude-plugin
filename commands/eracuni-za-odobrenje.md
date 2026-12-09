---
description: Go through received e-invoices in Kigo.Cloud that wait for approval and approve or reject them
---

1. Call `get_next_steps` and take the step `received_einvoices`; for more than the listed ones use
   `list_received_einvoices` with status `delivered`.
2. For each e-invoice show the supplier, number, date and amount; on request read it with `get_received_einvoice`
   (with its lines).
3. Suggest approve or reject (for example a duplicate, a wrong amount or an unknown supplier is worth a look) and
   wait for the user's decision on each.
4. Call `approve_received_einvoice` or `reject_received_einvoice` (a rejection needs a reason) only after the yes.
5. At the end list what was approved, rejected and left.
