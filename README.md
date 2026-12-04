# DHAARA Finance Manager — MVP starter

This is a runnable **local prototype**, not a production accounting system.

## Run locally
1. Install Node.js 20+.
2. Extract this folder.
3. Run `npm install`
4. Run `npm run dev`
5. Open the local URL shown by Vite.

## Included in this prototype
- Dashboard with fund, expense and account summaries
- Multiple accounts (Bank, Cash, UPI)
- Add funds and automatically increase selected account balance
- Create internal expense vouchers and supplier-bill records
- Paid expenses deduct from the selected account
- Unpaid bills do not deduct funds; they can be marked paid later
- PDF download for internal documents
- Transaction history, supplier list, basic reports and CSV export
- Browser localStorage persistence

## Important limitations — do not use as live company books yet
- Data is stored only in the current browser/device. It is not shared between partners.
- Role selector is only a UI preview. There is no real login, server-side authorization, or accountant permission enforcement.
- No cloud database, file upload, bank integration, approval workflow, GST-compliant invoice generation, or automated backups.
- The current "Partially Paid" status is only a label; partial payment allocation is not implemented.
- Supplier bills are records of external invoices. The generated PDF is an internal record/voucher, not a supplier's GST tax invoice.
- This prototype uses a simple single-amount document model, not itemized GST accounting.

## Production build plan
Recommended production stack:
- React + Vite + Tailwind CSS frontend
- Node.js + Express API
- MongoDB with transactions enabled (replica set)
- JWT/session authentication with HTTP-only secure cookies
- RBAC roles: Partner 1, Partner 2, Accountant
- Object storage for original supplier bill scans and generated PDFs
- Append-only ledger entries for capital, receipts, expenses, refunds and transfers
- Atomic posting: payment + ledger entry + account balance update in one database transaction
- Approval rules configurable by amount and user
- Daily encrypted backups and audit log

## Suggested production collections
`companies`, `users`, `accounts`, `suppliers`, `documents`, `ledgerEntries`, `approvals`, `attachments`, `auditLogs`.

## Critical accounting rules
1. Draft/unpaid documents never reduce cash/bank balances.
2. Paid transactions are posted exactly once with an idempotency key.
3. Transfers between company accounts create paired debit/credit ledger entries and do not change total company funds.
4. Refunds/reversals create new reversing entries; posted ledger records are never silently edited/deleted.
5. Reconcile book balances against bank statements.
6. Keep supplier's original invoice separate from the company's internal voucher.


## Branded PDF invoice template

PDF downloads now use the supplied DHAARA invoice reference: minimal white layout, DHAARA logo, dark header, teal/brown divider, item table, payment and totals blocks, terms, company contact footer, and the supplied blue DHAARA stamp. The current MVP records one description and one amount per document, so the PDF displays that as one product/service row (Qty 1). Add your actual company address, phone, email and GSTIN in Settings before generating real documents. The generated PDF is an internal record and does not replace a supplier's GST tax invoice.
