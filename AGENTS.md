# Repository Guidelines

## Stack

- Node.js with CommonJS modules.
- Express 4 and body-parser provide the HTTP server and JSON request parsing.
- The browser UI is plain HTML, CSS, and JavaScript under `public/`.
- Application records are stored in `data/db.json` through `lib/store.js`.

## Module map

### `routes/`

- `routes/customers.js` — customer listing and Khata settlement endpoint.
- `routes/orders.js` — order listing, lookup, creation, and cancellation endpoints.
- `routes/products.js` — product listing and active coupon endpoint.
- `routes/reports.js` — dashboard, GST reconciliation, pricing preview, and admin export endpoints.

### `lib/`

- `lib/coupons.js` — coupon lookup, validation, and discount calculation.
- `lib/dates.js` — date formatting, normalization, and fiscal-year helpers.
- `lib/inventory.js` — product lookup, sellable-stock checks, stock deduction, release, and summaries.
- `lib/invoice.js` — invoice figures and printable HTML rendering.
- `lib/ledger.js` — customer balances, Khata debits/reversals, and settlements.
- `lib/orders.js` — order creation, lookup, cancellation, and filtering.
- `lib/pricing.js` — subtotals, discounts, and order totals.
- `lib/reports.js` — dashboard summary and GST reconciliation.
- `lib/store.js` — synchronous JSON database read/write and audit logging.
- `lib/tax.js` — item GST-rate lookup and CGST/SGST split.

## Commands

- `npm start` — starts the app with `node server.js` (port 3000 by default; `PORT` overrides it).
- `node --test` — runs tests using Node’s built-in test runner.

## Rules

1. Write characterization tests before changing behaviour.
2. Change only the module or modules the ticket is about.
3. Tests must use in-memory data; never read or write `data/db.json`.
4. Add no dependencies.
5. Make the smallest fix that works.

## Current ticket

Cannot sell the last sellable unit in stock, and cancelling an order never restores stock. Allowed files: `lib/inventory.js` and `lib/orders.js` (cancel only).
