# Research: sources/rust/library/coretests/tests/panic/location/file_a.rs

## Purpose
This helper file provides stable `Location::caller()` call sites for panic location equality and ordering tests.

## Important APIs/Data Structures
It imports `core::panic::Location` and defines public const functions `one`, `two`, and `three`, each returning `&'static Location<'static>`.

## Control Flow
Each function immediately returns `Location::caller()`. There is no branching or runtime-only logic.

## Dependencies
It depends on `Location::caller` being usable in const functions and on the file's line positions remaining stable relative to ordering tests.

## Integration Points
`panic/location.rs` imports this module and uses its three locations in the `LOCATIONS` array.

## Risks
Line movement changes the expected order encoded in `panic/location.rs`. Making these functions non-const would break const-call-site coverage.

## Test/Build Signals
Successful compilation and passing `location_eq`/`location_ord` indicate these call sites remain usable and ordered as expected.
