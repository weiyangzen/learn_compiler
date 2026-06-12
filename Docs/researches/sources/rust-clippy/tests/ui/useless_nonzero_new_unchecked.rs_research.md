# Research: sources/rust-clippy/tests/ui/useless_nonzero_new_unchecked.rs

## Purpose
Tests replacing unsafe `NonZero*::new_unchecked` calls with const-safe constructors when the input is known nonzero and MSRV permits it.

## Important APIs/Data Structures
Primary lint: `clippy::useless_nonzero_new_unchecked`. Uses `NonZero`, `NonZeroUsize`, const/static items, `const fn`, `#[clippy::msrv]`, and macros wrapping unsafe expressions.

## Control Flow
Const and static literals trigger diagnostics. Older MSRV, runtime-dependent input, performance-sensitive const fn, and macro-generated unsafe wrappers remain controls.

## Dependencies
Depends on `std::num` nonzero integer APIs and Clippy MSRV configuration.

## Integration Points
Checks lint applicability across const blocks, statics, associated constructors, and macro spans.

## Risks
A bad suggestion may introduce runtime panics, violate MSRV, or rewrite macro-expanded unsafe code incorrectly.

## Test/Build Signals
UI comments mark expected diagnostics; MSRV attributes gate which sections should lint.
