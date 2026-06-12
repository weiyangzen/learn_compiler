# Research: sources/rust-clippy/tests/ui/useless_conversion_try.rs

## Purpose
Companion coverage for redundant `TryFrom` and `TryInto` calls where fallible conversion is effectively identity or infallible to the target type.

## Important APIs/Data Structures
Primary lint: `clippy::useless_conversion`. Uses `T::try_from`, `.try_into().unwrap()`, `String::try_from`, `TryFrom::try_from`, `format!`, and generic bounds.

## Control Flow
Generic identity conversions trigger diagnostics; `test_generic2` keeps cases where target type differs under generic `Into` and `From` bounds.

## Dependencies
Depends on standard `TryFrom` and `TryInto` traits plus Clippy lint allowances for fallible conversion style.

## Integration Points
Complements the main useless conversion test by exercising fallible conversion lowering and type inference.

## Risks
The lint must avoid treating genuinely fallible or target-changing conversions as removable.

## Test/Build Signals
`deny(clippy::useless_conversion)` ensures marked try-conversion cases are hard failures in UI output.
