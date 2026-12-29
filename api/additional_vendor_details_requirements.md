# Vendors: what the app still needs from the API

For the backend team. December 2026.

## Why this is needed

The mobile app now uses the live Vendors endpoints for the list, the vendor page, New and Edit vendor, quick edit and Delete (`GET Vendors`, `GET Vendors/{id}`, `GET Vendors/FormOptions`, `POST Vendors/Save`, `POST Vendors/QuickUpdate`, `POST Vendors/Delete`).

Some parts of the vendor pages still have no endpoint:

- Some still read the old bundled sample (fake records).
- Some show "Coming soon".
- Some were removed or hidden until the data exists.

This document lists each one, what the app shows with it, and the endpoint it needs. The shapes follow the live contract:

- the `{statusCode, statusMessage, response: [...]}` envelope
- UUID ids and `P-` codes (one series with customers)
- balances per currency, never added across currencies
- `Page` for lists (`items, page, pageSize, total, hasMore`)
- `Idempotency-Key` on every write
- `version` on records

A vendor's balance is below zero while you owe them (staging: john, SAR −475). The app shows it as "to pay 475". The endpoints below keep the server's sign.

## Priority

1. **Vendor ledger statement** (sample data today).
2. **The vendor's documents**: purchases, payments, orders and transactions (removed from the page today).
3. **Close invoices**: set a payment against purchases (Coming soon today).
4. **List figures and filters**: purchases, paid, pending; branch; added by.
5. **Form fields `Vendors/Save` does not take yet**: opening balance, GSTIN, state code, second contact, the Arabic registration and contact fields, branch, map location.
6. **Export** (Coming soon today).
7. **Hidden actions**: New payment, Print invoices, PDR (post-dated cheques).

## 1. Vendor ledger statement

**Where:** Vendor page → Ledger statement. The page shows:

- the opening balance
- every entry with its running balance
- post-dated cheques
- a balance sparkline
- a period picker
- Export PDF

**Today:** the bundled `statement_sample.json`, or the `vendor_report_sample.json` ledger when the sample has no book. The closing figure already comes from the live balance.

### GET `Statements`

The same endpoint as the customer statement (see `additional_customer_detail_requirements.md`), with `party=vendor`.

```json
{
  "statusCode": 200,
  "statusMessage": "Success",
  "response": [
    {
      "party": "vendor",
      "id": "2433d68f-b17b-4972-a246-05160ba8bdbb",
      "code": "P-00001",
      "name": "john",
      "currency": "SAR",
      "asOf": "2026-12-29",
      "fyStartMonth": 1,
      "opening": 0,
      "openingDate": "2026-01-01",
      "closing": -475.0,
      "entries": [
        {
          "date": "2026-05-12",
          "voucher": "PR00963",
          "type": "purchase",
          "description": "Purchase",
          "account": "",
          "debit": 0,
          "credit": 1040.0,
          "balance": -1040.0,
          "document": { "type": "purchase", "id": "5c9a1e22-0f4d-4a7b-b3c8-7e2d6f1a0b44" }
        },
        {
          "date": "2026-06-02",
          "voucher": "PMT00944/BK",
          "type": "payment",
          "description": "Payment - bank",
          "account": "ALRAJHI BANK",
          "debit": 565.0,
          "credit": 0,
          "balance": -475.0,
          "document": { "type": "payment", "id": "9e3b7c10-2a5d-4f6e-8b19-c0d4a7e2f533" }
        }
      ],
      "cheques": [],
      "balanceTrend": [
        { "date": "2026-05-12", "balance": -1040.0 },
        { "date": "2026-12-29", "balance": -475.0 }
      ]
    }
  ]
}
```

| Field | Rule |
|---|---|
| `type` | `opening`, `purchase`, `payment`, `purchaseReturn`, `debitNote`, `journal` |
| `balance` | Running balance after the entry, in the server's sign: below zero is owed to the vendor. |
| `cheques` | Post-dated cheques you gave the vendor that are not cleared yet. |
| Errors | `404` for an unknown vendor; `403` without permission to see vendors. |

PDF: `GET Statements/File?party=vendor&id=…&from=…&to=…&format=pdf&lang=en`.

## 2. The vendor's documents

**Where:** Vendor page. The sample build had Orders, Invoices (purchases), Payments and Transactions tabs, each row opening its document. These were removed because `GET Vendors/{id}` has no documents.

### GET `Vendors/{id}/Documents`

Query: `kind` (`purchases`, `payments`, `orders`, `all`), `from`, `to`, `page`, `pageSize` (20, 50 or 100).

```json
{
  "statusCode": 200,
  "statusMessage": "Success",
  "response": [
    {
      "currency": "SAR",
      "totals": { "count": 4, "amount": 2340.0, "paid": 1865.0, "balance": 475.0 },
      "items": [
        {
          "id": "5c9a1e22-0f4d-4a7b-b3c8-7e2d6f1a0b44",
          "kind": "purchase",
          "number": "PR00963",
          "vendorInvoice": "INV-7781",
          "date": "2026-05-12",
          "dueDate": "2026-06-11",
          "currency": "SAR",
          "amount": 1040.0,
          "paid": 565.0,
          "balance": 475.0,
          "status": "partPaid"
        },
        {
          "id": "9e3b7c10-2a5d-4f6e-8b19-c0d4a7e2f533",
          "kind": "payment",
          "number": "PMT00944/BK",
          "date": "2026-06-02",
          "currency": "SAR",
          "amount": 565.0,
          "mode": "bank"
        }
      ],
      "page": 1,
      "pageSize": 50,
      "total": 4,
      "hasMore": false
    }
  ]
}
```

`totals` cover the whole filter, not the page.

The vendor page also had a summary card: opening balance, pending deposits and the number of orders. These can come in `GET Vendors/{id}` as:

```json
{
  "summary": {
    "currency": "SAR",
    "opening": { "amount": 0, "side": "credit" },
    "pending": 0,
    "orders": 2,
    "purchases": 4
  }
}
```

## 3. Close invoices

**Where:** Vendor page → Close invoices (Coming soon today). It sets a payment voucher (or the money paid in advance, the "wallet") against open purchases.

### Open documents: GET `Vendors/{id}/Open`

```json
{
  "statusCode": 200,
  "statusMessage": "Success",
  "response": [
    {
      "currency": "SAR",
      "wallet": 150.0,
      "payments": [
        { "id": "9e3b7c10-2a5d-4f6e-8b19-c0d4a7e2f533", "number": "PMT00944/BK", "date": "2026-06-02", "amount": 565.0, "unallocated": 150.0 }
      ],
      "purchases": [
        { "id": "5c9a1e22-0f4d-4a7b-b3c8-7e2d6f1a0b44", "number": "PR00963", "date": "2026-05-12", "amount": 1040.0, "paid": 565.0, "balance": 475.0 }
      ]
    }
  ]
}
```

### POST `Vendors/CloseInvoices`

Header `Idempotency-Key`.

```json
{
  "id": "2433d68f-b17b-4972-a246-05160ba8bdbb",
  "version": 2,
  "paymentId": "9e3b7c10-2a5d-4f6e-8b19-c0d4a7e2f533",
  "amounts": [
    { "purchaseId": "5c9a1e22-0f4d-4a7b-b3c8-7e2d6f1a0b44", "amount": 150.0 }
  ]
}
```

Response: the updated `Vendors/{id}/Open` object. Errors:

- `400` with fields such as `amounts[0].amount`, when more than the purchase balance or the payment holds
- `409` when the vendor changed elsewhere

## 4. List figures and filters

**Where:** the Vendors list cards and their summary.

**Today:** a `GET Vendors` row has `invoices` and `balances` only. The app used to show purchase amount, payment and pending deposits, and offered Branch and Added by filters. These are hidden until the row carries them.

Add to each `GET Vendors` row:

```json
{
  "balances": [
    { "currency": "SAR", "amount": -475.0, "purchases": 2340.0, "paid": 1865.0, "pending": 0 }
  ],
  "branch": { "id": "3f1c9b2e-5a7d-4c11-8e20-6b9d0f2a4c33", "name": "Main" },
  "addedBy": { "id": "u-7", "name": "admin" },
  "flags": { "closeInvoice": true }
}
```

Add to the `GET Vendors` query:

| Parameter | Meaning |
|---|---|
| `branch` | A branch id; empty means all of the person's branches |
| `addedBy` | A user id |
| `flag` | `toPay`, `advance`, `closeInvoice`, `pending` |

Add `sort` values: `balance`, `-balance`, `purchases`, `-purchases`.

The FormOptions (or a list endpoint) would also send `branches` and `users` (for Added by), each a list of `{id, label}`.

## 5. Form fields `Vendors/Save` does not take yet

The New and Edit vendor form has these fields built but hidden. Add them to `PartySave` (or a vendor variant of it), and to `GET Vendors/{id}` so Edit can show them:

| Field | Shape | Notes |
|---|---|---|
| `openingBalance` | `{ "amount": 500.0, "side": "credit" }` | `credit`: you owe them; `debit`: they owe you. New vendors only, or with its own permission. |
| `gstin` | string | Indian GST number, for vendors in India. |
| `stateCode` | string | GST state code. |
| `secondPhone` | string | A second contact number. |
| `branch` | branch id | The branch the vendor belongs to. |
| `location` | `{ "lat": 24.6905, "lng": 46.6851 }` | The map pin of the address. |
| `alt.code`, `alt.cr`, `alt.vat`, `alt.stateCode` | strings | The Arabic copy of the registration details, as the web's "Details (Arabic)". Only when they differ from the English. |
| `address.alt.building`, `.postal` | strings | Only when they differ from the English. |
| `contact.alt.phone`, `contact.alt.secondPhone` | strings | Arabic contact numbers, as on the web. |

## 6. Export

**Where:** Vendors list → Export (Coming soon today). The web offers Export vendors (Excel), Print/PDF outstanding, and Print.

`GET Vendors/Export?format=xlsx|pdf&scope=all|outstanding&search=&type=&sort=` returns the file (or a short-lived URL) for the list as filtered.

## 7. Hidden actions on the vendor page

These are built in the app but hidden. Each needs only the endpoint named:

| Action | Endpoint |
|---|---|
| New payment to this vendor | `POST Payments/Save` with `vendorId` (the Payments module is not on the API yet either) |
| Print invoices | `GET Vendors/{id}/Documents/File?kind=purchases&from=&to=&format=pdf` |
| PDR (post-dated cheques) | `GET Vendors/{id}/Cheques`: cheques given and not cleared, with date, due date, bank, number and amount |

## Questions for the backend team

- Can a vendor's `code` be changed after it is made? The app sends it back unchanged on Edit today.
- `Vendors/QuickUpdate` needs `version`, but list rows carry none, so the app reads `GET Vendors/{id}` first. Could list rows include `version`?
- Is the Arabic company name required for vendors, as on the web? The app requires it today; the API does not.
- Which permissions guard the opening balance and Close invoices? The app hides each action the server does not list in `actions`.
