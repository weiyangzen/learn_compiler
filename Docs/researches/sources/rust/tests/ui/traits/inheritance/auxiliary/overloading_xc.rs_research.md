# Research: sources/rust/tests/ui/traits/inheritance/auxiliary/overloading_xc.rs
## Purpose
This Rust UI test exercises supertrait inheritance in `sources/rust/tests/ui/traits/inheritance/auxiliary/overloading_xc.rs`. Its expected harness mode is auxiliary crate, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module.

## Important APIs/Data Structures
- Line 4: `trait MyNum`.
- Line 8: `struct MyInt`.
- Line 13: `type Output`.
- Line 15: `fn add`.
- Line 19: `type Output`.
- Line 21: `fn sub`.
- Line 25: `type Output`.
- Line 27: `fn mul`.
- Line 31: `fn eq`.
- Line 33: `fn ne`.
- Line 38: `fn mi`.
- Line 12: `impl Add for MyInt`.
- Line 18: `impl Sub for MyInt`.
- Line 24: `impl Mul for MyInt`.
- Line 30: `impl PartialEq for MyInt`.
- Line 36: `impl MyNum for MyInt`.
- Line 13: associated or free item `Output`.
- Line 15: associated or free item `add`.
- Line 19: associated or free item `Output`.
- Line 21: associated or free item `sub`.
- Line 25: associated or free item `Output`.
- Line 27: associated or free item `mul`.
- Line 31: associated or free item `eq`.
- Line 33: associated or free item `ne`.
- Line 38: associated or free item `mi`.

## Control Flow
- The fixture should type-check or run through the UI harness without annotated compiler diagnostics.

## Dependencies
- Imports `std::cmp::PartialEq` into the test namespace.
- Imports `std::ops::{Add, Sub, Mul}` into the test namespace.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.
- This is an auxiliary crate intended to be built by another UI test via `aux-build`, so its public items are integration surface for companion fixtures.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- Downstream fixtures may rely on these public definitions, so changing names or signatures can break tests outside this single file.

## Test/Build Signals
- Inferred test mode: `auxiliary crate`.
- No inline `//~` diagnostics were found, so successful checking/running is the primary signal.
