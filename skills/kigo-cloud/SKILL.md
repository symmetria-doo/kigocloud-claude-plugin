---
name: kigo-cloud
description: How the tools of the Kigo.Cloud connector fit together, for questions about a Kigo.Cloud account (Croatian invoicing, retail, stock, vehicle service and online booking program) - items and stock, customers and suppliers, invoices, offers and payments, sales reports, e-invoices, bookings, the event calendar, service jobs and complaints. Use when the user asks about their Kigo.Cloud data or wants an offer, invoice, customer, item, booking or calendar event made, or an invoice cancelled, in Kigo.Cloud.
---

# Kigo.Cloud

Kigo.Cloud is an invoicing, retail and service program used in Croatia. The connector reads and, with a key that
may write, changes the data of one business unit (poslovnica) of one company. Amounts are in EUR. OIB is the
Croatian tax number (11 digits). Users often write in Croatian; the words they use are listed at the end.

## What the connector does and does not do

- It reads almost everything the account has: items, customers and suppliers, invoices and offers with payments,
  sales, stock and warehouse documents, gift vouchers, advances, e-invoices, recurring invoices, bookings, the event
  calendar, vehicle service jobs, complaints, company data and working hours.
- With a key that may write it makes and changes offers, sends documents to e-mail, changes payment statuses, makes
  customers, items, item groups, bookings and calendar events, and approves,
  rejects or marks paid received e-invoices.
- With a key that may issue invoices it also issues an invoice and cancels it in full or in part. These are
  fiscal documents: they are fiscalized at once and can not be changed afterwards.
- It never sends or fiscalizes an e-invoice and never makes advances. Those are made in Kigo.Cloud itself.
- Only the tools that the API key and the package allow are listed. Tools for vehicle service, complaints and
  online booking need the Business package and the module turned on.

## Finding things

- **What waits today**: `get_next_steps` shows a window with received e-invoices to approve, overdue unpaid
  invoices and sent offers without an answer, each with a count and the oldest documents. Start there when the user
  asks what to do or where things stand; the commands of the plugin (`/podsjetnici-kupcima`, `/eracuni-za-odobrenje`,
  `/ponude-bez-odgovora`) go through one step.
- **An item**: `list_items` with `search` (text in code, name or barcode). With an exact code use
  `get_item_by_code`. The `id` of the answer is the `id_item` other tools take.
- **Stock**: `stock_of_item` for one item in every warehouse; `stock_list` for a whole warehouse
  (`list_warehouses` gives the warehouses).
- **A customer or supplier**: `find_client_by_oib` when there is an OIB; otherwise `list_clients` with `search`.
  `partner` separates suppliers. `get_client_by_code` takes the company's own code of the client.
- **A customer on the phone**: `find_customer_by_phone` (online booking) compares the last 7 digits.
- **Documents**: `list_documents` filters by buyer (`id_client`), payment status, number and type (invoice,
  offer, order, advance). `get_document` gives the lines, buyer, payment and the fiscal codes. Payments recorded on a
  document are in `list_document_payments`; whether it was e-mailed is in `document_email_status`.
- **IDs and codes** that other tools ask for (units, VAT rates, countries, languages, KPD codes, notes, employees,
  payment cards, service types and locations, vehicle makes and models, complaint types) come from
  `get_code_list`; its `index` list says which list gives which ID.

## Reports

- `sales_report` gives the totals of a period, per employee and per item group, the same sums as the screen
  Promet; `sales_per_item` gives the same period per item. A period stays within one year.
- Reports, stock lists, gift voucher lists and advances have a low limit per minute. An answer with HTTP 429 says
  after how many seconds the next call is accepted; asking for the same thing again right away does not help.
- Lists come in pages (`page`, `page_size`, at most 100 rows). `total_items` or `itemCount` tells whether more
  pages exist. Some lists take `modified_since` to fetch only what changed.

## Making things

Confirm with the user what will be made before calling a tool that writes, and show the result afterwards.

- **Offer**: `create_offer` with the customer (`client`), the lines (`items`, by item code with quantity; an
  unknown code makes a new item) and the PIN of the employee who makes it (`pin`), which only the user knows. The
  offer is not fiscalized.
- **Change an offer**: `update_offer` with the offer `id` and `pin`. `items` replaces all lines, so read the offer
  with `get_document` first and send the whole new list (kept lines with their new quantity, price or discount, and
  the new ones). Buyer, note and dates change without `items`. Only offers of this year; an invoice is never changed.
- **Send by e-mail**: `send_document_email` sends an invoice or offer with its PDF to the buyer (or to `email`).
  It goes out at once; confirm the address with the user first.
- **PDF**: `get_document` gives `pdf_url` and `app_url`, links the user opens in Kigo.Cloud while signed in.
- **Invoice**: `create_invoice` takes the same customer, lines and PIN as an offer, plus `payment` (T bank
  transfer, G cash, K card with `id_payment_card`, O other). It is fiscalized at once and the stock goes down.
  Before the call show the user the buyer, every line with quantity and price, the total and the payment, and
  call only after a clear yes. Send `internal_number` (for example the order number) so a repeated call does not
  issue a second invoice.
- **Cancel an invoice**: `cancel_invoice` cancels the whole invoice (storno, a new fiscalized document with
  negative amounts). `partial_cancel_invoice` returns only some items: read the invoice with `get_document`, send
  each returned `id_item` with its quantity; an invoice paid as O needs `refund_payment`. Its answer lists what
  can still be returned. Both need the PIN and a clear yes from the user first.
- **Payment status**: `set_document_pay_status` with an ID from `get_code_list` `pay_statuses` (paid, accepted
  offer...). It records no payment and changes nothing else on an issued invoice.
- **Item groups**: `create_category` and `update_category`.
- **Customer or item**: `create_client`, `create_item`; `update_client` and `update_item` change only the fields
  sent. An item price is given with VAT.
- **Booking** (Business, online booking on): `booking_config` (rules, locations, required fields) ->
  `list_booking_services` -> `find_free_booking_slots` -> `create_booking` with a free time from the slots ->
  `confirm_booking` or `reject_booking` when the business must confirm. `reschedule_booking` and `cancel_booking`
  change it later; `list_closed_days` shows closures and absences.
- **Calendar event**: `create_calendar_event` with title and start (end defaults to one hour later, `all_day`
  for a whole day, optional client, colour and e-mail `reminder`). `list_calendar_events` shows a period of up to
  93 days with every type of event; only events with `editable: true` change with `update_calendar_event` and
  `delete_calendar_event`, the others belong to a service job, a booking or assembly.
- **Received e-invoices**: `approve_received_einvoice` or `reject_received_einvoice` while the status is delivered
  (a rejection is also reported to the Tax Administration); `mark_received_einvoice_paid` with the amount paid.

## Formats

- Dates `YYYY-MM-DD`, times `HH:MM`, date and time `YYYY-MM-DD HH:MM`, in the time zone of Croatia.
- Decimal numbers with a dot.
- Documents have a number such as `94/POSL2/1` (number / business premises / device); the `id_pos` of a document
  is what the tools take.
- An error answer starts with the HTTP status and carries a message that says what was wrong.

## Words users use

| Croatian | Meaning in the tools |
|---|---|
| artikl, usluga, šifra | item, service, code |
| grupa | item group (category) |
| kupac, dobavljač, partner | customer, supplier (client) |
| račun, R1/R2 | invoice |
| ponuda | offer |
| narudžba | order |
| predujam, avans | advance invoice |
| uplata, plaćeno, djelomično plaćeno | payment, pay status |
| promet | sales |
| zaliha, stanje skladišta, skladište | stock, warehouse |
| primka, izdatnica, međuskladišnica, otpis | warehouse documents (receipt, issue note, transfer, write-off) |
| eRačun, primljeni, poslani | e-invoice, received, sent |
| ponavljajući račun | recurring invoice |
| poklon bon, vrijednosni kupon | gift voucher |
| rezervacija, termin | booking, time slot |
| kalendar događaja, događaj | event calendar, event |
| servis vozila, radni nalog, prijem | vehicle service job, service order |
| reklamacija | complaint |
| poslovnica, lokacija | business unit, service location |
| PDV | VAT |
| OIB | Croatian tax number |
