# Kigo.Cloud for Claude

Kigo.Cloud is an invoicing, retail, stock, vehicle service and online booking program used by companies in
Croatia. This plugin connects Claude to a Kigo.Cloud account and adds a skill that explains how the tools of the
connector fit together: how to find an item and its stock, a customer by OIB, an invoice and its payments, how to
read sales of a period, and how to make an offer, a booking or a calendar event.

## What it contains

- `.mcp.json`: the Kigo.Cloud MCP connector, `https://app.kigo.cloud/mcp` (the same connector as in the Claude
  directory). The first use opens the Kigo.Cloud login; the administrator of the account allows access, read only
  or read and write, on the screen Pristup za AI asistenta. Every access is listed with the API keys of the account
  and can be revoked there.
- `skills/kigo-cloud/SKILL.md`: the skill. It is text only; it runs nothing and fetches nothing by itself.
- `commands/`: four commands, text only: `/sljedeci-koraci` (what waits today), `/podsjetnici-kupcima` (reminders
  of overdue invoices by e-mail), `/eracuni-za-odobrenje` (received e-invoices to approve or reject) and
  `/ponude-bez-odgovora` (sent offers without an answer). Each change or e-mail waits for your yes.

## What it sends and fetches

Only the connector talks to a server: it calls the Kigo.Cloud server of the account with the access the
administrator allowed, and gets back the data of that account (items, customers, documents, reports, stock,
bookings and the rest). The plugin runs no code on your computer.

With a key that may issue invoices the connector also issues an invoice and cancels it in full or in part. These
are fiscal documents that can not be changed afterwards, so the assistant asks for your yes first. E-invoices are
not sent or fiscalized and advances are not made through the connector; that is done in Kigo.Cloud itself.

## Requirements

A Kigo.Cloud account on the Standard package or above (vehicle service, complaints and online booking need
Business). More: https://www.kigocloud.com, questions: info@kigocloud.com.

## License

MIT, see LICENSE.
