---
description: Remind customers of overdue unpaid Kigo.Cloud invoices by e-mail, one by one, each after your yes
argument-hint: "[days overdue, e.g. 30]"
---

1. Call `get_next_steps` with `limit` 20 and take the step `overdue_invoices`. If $ARGUMENTS gives a number of days,
   keep only the invoices at least that many days late.
2. Show the list: number, customer, amount, days late, e-mail of the customer. Invoices without a customer or an
   e-mail can not be reminded: list them apart, so the user can call those customers.
3. Write one short, polite reminder text in Croatian (the invoice number, the amount, the due date, a request to pay
   or to ignore the message if it is already paid) and show it.
4. For each invoice the user approves, call `send_document_email` with the invoice `id_pos` and the reminder as
   `message` (the invoice PDF goes with it). Never send without a clear yes; one yes may cover the listed invoices.
5. If the user says an invoice is already paid, offer `set_document_pay_status` with the paid status
   (`get_code_list` `pay_statuses`).
6. At the end list what was sent and what was left.
