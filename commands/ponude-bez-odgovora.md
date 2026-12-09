---
description: Go through Kigo.Cloud offers sent to customers without an answer and decide the next step for each
---

1. Call `get_next_steps` and take the step `sent_offers`.
2. For each offer show the number, customer, amount, date and validity, oldest first.
3. Suggest the next step for each: a reminder to the customer (`send_document_email` with a short message), accepted
   or refused (`set_document_pay_status` with the offer statuses from `get_code_list` `pay_statuses`), or a change of
   the offer (`update_offer`).
4. Do each step only after the user's yes, and at the end list what was done.
