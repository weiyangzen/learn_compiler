# Research: sources/rust/library/coretests/tests/panic/location/file_b.rs

## Purpose
This helper file supplies a second set of stable `Location::caller()` call sites for cross-file ordering tests.

## Important APIs/Data Structures
It imports `Location` and exposes public const functions `one`, `two`, and `three`, returning static location references.

## Control Flow
Each function directly returns `Location::caller()` with no additional logic.

## Dependencies
It depends on const support for `Location::caller` and on stable file/line positions.

## Integration Points
`panic/location.rs` uses these functions in its shuffled `LOCATIONS` table, interleaving them with file A and C locations.

## Risks
Any formatting or line-count edit changes source locations and can invalidate ordering expectations. The helper has no independent runtime assertions.

## Test/Build Signals
The relevant signals are successful compilation and passing `location_eq` and `location_ord` in the parent module.
