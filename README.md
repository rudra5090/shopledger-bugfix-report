# ShopLedger Bug Fix Report

This repository documents a focused fix for two ShopLedger defects: order history date sorting/filtering and Khata settlement amount handling.

## Defects

- Orders stored as `DD/MM/YYYY` were sorted lexically instead of by calendar date.
- Date picker filters (`YYYY-MM-DD`) returned incorrect results for those stored dates.
- A settlement amount received as a JSON string could concatenate with the settled total and corrupt the balance. Non-numeric amounts were accepted.

## Changes

- Compare chronological date keys for newest-first order sorting and inclusive `from` / `to` filters.
- Convert numeric settlement strings before updating ledger totals.
- Reject zero, negative, blank, and non-numeric amounts without mutating the ledger.
- Preserve the existing `DD/MM/YYYY` output contract of the date normalization helper.

## Verification

- `node --test`: 15 tests passed, 0 failed.
- Confirmed date sorting and date-picker filtering in the isolated application copy.
- Confirmed a test settlement of ₹500 updates the sample balance from ₹1,232.01 to ₹732.01.
- Confirmed the original local database file remained unchanged.

This repository contains the bug-fix report only; it does not include the application database or customer records.
