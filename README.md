# ShopLedger Bug Fix Report

## Summary

This report documents fixes for two ShopLedger issues: Order History sorted dates as text and applied date-picker filters incorrectly to stored dates; Khata settlements could corrupt customer balances when request amounts arrived as strings.

## User Impact

Orders use `DD/MM/YYYY` dates, while the browser date picker submits `YYYY-MM-DD`. Treating these as plain strings caused orders to appear out of chronological order and caused valid dates in a selected range to be omitted. A JSON request can carry an amount as a string. Adding that string directly to a numeric settled total concatenated text instead of adding money.

## Reproduction

The regression checks used in-memory fixtures with order dates `15/03/2022`, `30/01/2022`, and `28/12/2021`. Before the fix, the observed order IDs were `[2, 3, 1]` rather than newest-first `[1, 2, 3]`. A date filter starting at `2022-01-30` failed to include later matching dates.

For a ledger with `totalSettled: 1200` and balance ₹1,232.01, applying a JSON string amount `"500"` produced `"1200500"` rather than a numeric total of `1700`. Non-numeric input such as `"nope"` was accepted.

## Fix

- Compare normalized calendar dates for newest-first order sorting.
- Convert date-picker values and stored `DD/MM/YYYY` values to comparable date keys for inclusive `from` and `to` filtering.
- Convert valid settlement amounts to numbers before calculation.
- Reject zero, negative, blank, and non-numeric settlement amounts before changing ledger totals or balances.
- Keep the date normalization helper's existing `DD/MM/YYYY` output format.

## Verification

- Added regression coverage alongside characterization tests in `test/orders-ledger.test.js`.
- Ran `node --test` in both the workshop and isolated temporary copy: 15 tests passed in each.
- Verified the fixed settlement result: ₹1,232.01 minus ₹500 becomes ₹732.01.
- Verified the isolated application with the date picker and Khata flow.
- Confirmed the original `data/db.json` checksum was unchanged; `package-lock.json` was absent and remained absent.

## Scope and Privacy

The fix was limited to order/date/ledger behavior and its relevant customer route handling. No application database, customer records, or dependency lockfile are included in this report repository. All test fixtures were in memory.

This repository is a report-only companion; it does not contain the ShopLedger application source.
