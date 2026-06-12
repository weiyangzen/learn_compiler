# Research: sources/rust/library/std/src/sys/pal/uefi/system_time.rs

## Purpose
This file implements UEFI system time access and conversion between `r_efi::efi::Time` and Rust `Duration` values anchored at UEFI's supported date range.

## Important APIs and Data Structures
Key APIs are `now`, `from_uefi`, and `to_uefi`. Constants define seconds per minute/hour/day and the timezone-adjusted anchor. The functions use `r_efi::efi::Time`, `RuntimeServices`, `Duration`, and `NonNull`.

## Control Flow
`now` obtains runtime services, calls `get_time`, panics on UEFI error, and returns initialized `Time`. `from_uefi` validates UEFI fields, computes days since 1900-01-01 using a date algorithm, normalizes timezone, and returns a `Duration`. `to_uefi` adjusts a duration into a requested timezone, converts days back to calendar fields, and either returns `Time` or an alternate timezone that would make conversion valid.

## Dependencies
The file depends on `super::helpers::runtime_services`, `r_efi::efi`, `MaybeUninit`, `NonNull`, and `crate::time::Duration`.

## Integration Points
It backs UEFI `SystemTime` conversions and is validated by UEFI tests that exercise boundary dates and timezones.

## Risks
Date arithmetic and timezone normalization are boundary-sensitive. `from_uefi` unwraps a checked signed addition after validation, so validation must remain sufficient. `to_uefi` asserts timezone range and has special handling for min/max representable UEFI dates.

## Test and Build Signals
`uefi/tests.rs` includes manual tests for start/end dates, timezone adjustment, and conversion round trips. Firmware runtime availability is still needed for `now`.
