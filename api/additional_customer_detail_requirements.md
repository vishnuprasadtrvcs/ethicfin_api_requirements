# Customers: what the app still needs from the API

For the backend team. December 2026.

## Why this is needed

The mobile app now uses the live Customers endpoints for the list, the customer page, New and Edit customer, and Delete (`GET Customers`, `GET Customers/{id}`, `GET Customers/FormOptions`, `POST Customers/Save`, `POST Customers/Delete`).

Some parts of the customer pages still have no endpoint:

- Some still read the old bundled sample (fake records).
- Some show "Coming soon".
- Some are hidden in the build.

This document lists each one, what the app shows with it, and the endpoint it needs. The shapes follow the live contract:

- the `{statusCode, statusMessage, response: [...]}` envelope
- UUID ids and `P-` codes
- balances per currency, never added across currencies
- `Page` for lists (`items, page, pageSize, total, hasMore`)
- `Idempotency-Key` on every write
- `version` on records

## Priority

1. **Customer statement** (sample data today).
2. **A customer's invoices** (sample data today).
3. **Open invoices and receipts on the customer page**, and **Close invoices** (Coming soon today).
4. **List figures and filters**: sales, paid, pending deposits; branch; flags.
5. **Form fields `Customers/Save` does not take yet**: opening balance, billing and shipping addresses, map location, category, tax, branch, second language.
6. **Export** (Coming soon today).
7. **Hidden actions**: New payment, Print invoices, Ledger statement, Aging report.

## 1. Customer statement

**Where:** Customer page → Statement. The page shows:

- the opening balance
- every entry with its running balance
- post-dated cheques
- a balance sparkline
- a period picker
- Export PDF

**Today:** the bundled `statement_sample.json`. The closing figure already comes from the live balance.

### GET `Statements`

Query: `party=customer`, `id` (the customer UUID), `from`, `to` (`YYYY-MM-DD`; both empty means every entry from the first), and `currency` (optional; empty means the customer's first currency).

```json
{
  "statusCode": 200,
  "statusMessage": "Success",
  "response": [
    {
      "party": "customer",
      "id": "b187529a-f719-4448-b873-b3ac87efe6cc",
      "code": "P-00002",
      "name": "RIya",
      "currency": "SAR",
      "asOf": "2026-12-29",
      "fyStartMonth": 1,
      "opening": 100.0,
      "openingDate": "2026-03-07",
      "closing": 966.0,
      "entries": [
        {
          "date": "2026-03-07",
          "voucher": "INV0029-2026",
          "type": "sale",
          "description": "Sale",
          "account": "",
          "debit": 535.3,
          "credit": 0,
          "balance": 635.3,
          "document": { "type": "sale", "id": "8d2f5a10-1c3e-4b8a-9f00-2a7c1e5d9b11" }
        },
        {
          "date": "2026-07-06",
          "voucher": "RECV0012",
          "type": "receipt",
          "description": "Receipt - bank",
          "account": "ALRAJHI BANK",
          "debit": 0,
          "credit": 200.0,
          "balance": 435.3,
          "document": { "type": "receipt", "id": "0b6e2c44-7d1a-4f3e-8c55-91a0d2e4f6b7" }
        }
      ],
      "cheques": [
        {
          "date": "2026-10-01",
          "dueDate": "2026-10-27",
          "bank": "ALRAJHI BANK",
          "chequeNo": "CHQ 004512",
          "amount": 11.0
        }
      ],
      "balanceTrend": [
        { "date": "2026-03-07", "balance": 635.3 },
        { "date": "2026-12-29", "balance": 966.0 }
      ]
    }
  ]
}
```

| Field | Rule |
|---|---|
| `type` | `opening`, `sale`, `receipt`, `salesReturn`, `creditNote`, `journal` |
| `balance` | Running balance after the entry. Customer: positive means they owe you. |
| `document` | Opens the document; `null` for opening and journal lines. |
| `currency` | One currency per statement. A customer with balances in two currencies has two statements; the app asks for each. |
| Errors | `404` for an unknown or other company's customer; `403` without permission to see customers. |

### Statement PDF

`GET Statements/File?party=customer&id=…&from=…&to=…&format=pdf&lang=en` returns the PDF file (or a short-lived URL to it). The app names it `Statement-<name>_<from>-<to>.pdf`.

## 2. A customer's invoices

**Where:** Customer page → All invoices (and the latest invoices card on the page). Each row shows:

- number, date and due date
- branch
- amount, paid and balance
- status
- View and Receipt actions

**Today:** the invoices sample list.

### GET `Customers/{id}/Invoices`

Query: `from`, `to`, `status` (`all`, `open`, `paid`, `overdue`), `page`, `pageSize` (20, 50 or 100).

```json
{
  "statusCode": 200,
  "statusMessage": "Success",
  "response": [
    {
      "currency": "SAR",
      "totals": { "count": 5, "amount": 2650.0, "paid": 1684.0, "balance": 966.0 },
      "items": [
        {
          "id": "8d2f5a10-1c3e-4b8a-9f00-2a7c1e5d9b11",
          "number": "INV0029-2026",
          "date": "2026-03-07",
          "dueDate": "2026-04-06",
          "branch": "Main",
          "currency": "SAR",
          "amount": 535.3,
          "paid": 0,
          "balance": 535.3,
          "status": "overdue",
          "actions": ["view", "receipt"]
        }
      ],
      "page": 1,
      "pageSize": 50,
      "total": 5,
      "hasMore": false
    }
  ]
}
```

`totals` cover the whole filter, not the page. With more than one currency, `totals` becomes a list with one entry per currency.

## 3. Open invoices, receipts and Close invoices

**Where:** Customer page → the open invoices card, and the Close invoices action (which shows "Coming soon" today).

Close invoices lets the person set an unallocated receipt (or the customer's wallet) against open invoices.

### Open documents: GET `Customers/{id}/Open`

```json
{
  "statusCode": 200,
  "statusMessage": "Success",
  "response": [
    {
      "currency": "SAR",
      "wallet": 200.0,
      "opening": { "amount": 28.0, "closed": 0 },
      "receipts": [
        { "id": "0b6e2c44-7d1a-4f3e-8c55-91a0d2e4f6b7", "number": "RECV0012", "date": "2026-07-06", "amount": 200.0, "unallocated": 200.0 }
      ],
      "invoices": [
        { "id": "8d2f5a10-1c3e-4b8a-9f00-2a7c1e5d9b11", "number": "INV0029-2026", "date": "2026-03-07", "amount": 535.3, "paid": 0, "balance": 535.3 }
      ]
    }
  ]
}
```

### POST `Customers/CloseInvoices`

Header `Idempotency-Key`. Sets a receipt's (or the wallet's) money against invoices.

```json
{
  "id": "b187529a-f719-4448-b873-b3ac87efe6cc",
  "version": 3,
  "receiptId": "0b6e2c44-7d1a-4f3e-8c55-91a0d2e4f6b7",
  "amounts": [
    { "invoiceId": "8d2f5a10-1c3e-4b8a-9f00-2a7c1e5d9b11", "amount": 200.0 }
  ]
}
```

Response: the updated `Customers/{id}/Open` object. Errors:

- `400` with fields such as `amounts[0].amount`, when more than the invoice balance or the receipt holds
- `409` when the customer changed elsewhere

### POST `Customers/CloseOpeningBalance`

Same pattern: `{ "id", "version", "receiptId", "amount" }`, with an `Idempotency-Key`.

## 4. List figures and filters

**Where:** the Customers list cards, the list summary, and the dashboard's customer pulse.

**Today:** a `GET Customers` row has `invoices` and `balances` only. The app used to show sales, payment, pending deposits and a "paid share" bar, and offered branch and flag filters. These are hidden until the row carries them.

Add to each `GET Customers` row, per currency inside `balances`:

```json
{
  "balances": [
    { "currency": "SAR", "amount": 966.0, "sales": 2650.0, "paid": 1684.0, "pending": 0 }
  ],
  "branch": { "id": "3f1c9b2e-5a7d-4c11-8e20-6b9d0f2a4c33", "name": "Main" },
  "flags": { "closeInvoice": true, "onMap": false }
}
```

Add to the `GET Customers` query:

| Parameter | Meaning |
|---|---|
| `branch` | A branch id; empty means all of the person's branches |
| `flag` | `toCollect`, `advance`, `closeInvoice`, `noSales` |

Add `sort` values: `balance`, `-balance`.

## 5. Form fields `Customers/Save` does not take yet

The New and Edit customer form has these sections built but hidden. Add them to `PartySave`, and to `GET Customers/{id}` so Edit can show them:

| Field | Shape | Notes |
|---|---|---|
| `openingBalance` | `{ "amount": 250.0, "side": "debit" }` | `debit`: they owe you; `credit`: paid in advance. New customers only, or with its own permission. |
| `location` | `{ "lat": 24.6905, "lng": 46.6851 }` | The map pin of the customer address. |
| `billing` | Same as `address`, or `null` | `null` means "same as the customer address". |
| `shipping` | Same as `address`, or `null` | Used with `shipTo`. |
| `shipTo` | `customer`, `billing` or `own` | `own` needs `shipping`. |
| `category` | string, optional | Free text or an id from FormOptions. |
| `tax` | id from FormOptions | `none`, `standard`, `zero`, `exempt`, … The default tax on their invoices. |
| `branch` | branch id | The branch the customer belongs to. |
| `secondLanguage` | `ar` or `ms` | Which language `nameAlt` and `address.alt` are in. Today only Arabic is assumed. |
| `address.alt.building`, `.postal`, `.state` | strings | Only when they differ from the English. |

FormOptions would then also send `taxes` and `branches`, each a list of `{id, label}`.

## 6. Export

**Where:** Customers list → Export (Coming soon today).

`GET Customers/Export?format=pdf|xlsx&search=&type=&flag=&sort=` returns the file (or a short-lived URL) for the list as filtered. The web names it `Customers_<Company>_<date>.<ext>`.

## 7. Hidden actions on the customer page

These are built in the app but hidden. Each needs only the endpoint named:

| Action | Endpoint |
|---|---|
| New payment (receipt) for this customer | `POST Receipts/Save` with `customerId` |
| Print invoices | `GET Customers/{id}/Invoices/File?from=&to=&format=pdf` |
| Ledger statement | The `Statements` endpoint above, with `view=ledger` (every journal line, not grouped) |
| Aging report | `GET Customers/{id}/Aging`: buckets `current`, `1-30`, `31-60`, `61-90`, `90+` per currency |

## Questions for the backend team

- Can a customer's `code` be changed after it is made? The app sends it back unchanged on Edit today.
- Should `GET Customers/{id}` include the open documents (point 3), or stay separate?
- Which permissions guard the opening balance and Close invoices? The app hides each action the server does not list in `actions`.
