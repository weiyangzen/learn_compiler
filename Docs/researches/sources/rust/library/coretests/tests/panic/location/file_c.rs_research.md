# Research: sources/rust/library/coretests/tests/panic/location/file_c.rs

## Purpose
This helper file provides same-line, different-column `Location::caller()` call sites to test column ordering.

## Important APIs/Data Structures
It defines a `#[rustfmt::skip]` module `no_fmt` containing one-line public const functions `one`, `two`, and `three`, then re-exports them.

## Control Flow
Each helper function returns `Location::caller()`. The important behavior is source positioning: all three functions are intentionally kept on one line with different columns.

## Dependencies
It depends on `core::panic::Location`, rustfmt not rewriting the skipped module, and the parent test's ordering expectations.

## Integration Points
`panic/location.rs` imports this module and uses its re-exported functions to populate the final call sites in `LOCATIONS`.

## Risks
Formatting this file would destroy the column-ordering test setup. Edits inside the skipped one-liner can shift expected columns.

## Test/Build Signals
Passing `location_ord` confirms `Location` ordering accounts for these same-line column differences as expected.
