# Research: sources/rust-clippy/tests/ui/wild_in_or_pats.rs

## Purpose
Tests warnings for `_` used inside an or-pattern where other alternatives become redundant or misleading.

## Important APIs/Data Structures
Primary lint: `clippy::wildcard_in_or_patterns`. Uses string matches, exhaustive and non-exhaustive enums, exhaustive and non-exhaustive structs, and `dbg!` calls.

## Control Flow
String and exhaustive type matches with `_ | ...` trigger diagnostics. Non-exhaustive enum/struct cases are controls where wildcard alternatives may be future-proofing.

## Dependencies
Depends on Rust pattern matching and non-exhaustive attributes.

## Integration Points
Checks lint behavior for literal patterns, enum variants, struct patterns with `..`, and exhaustiveness metadata.

## Risks
Must avoid discouraging wildcard handling for non-exhaustive types where future variants matter.

## Test/Build Signals
UI comments mark expected `wildcard_in_or_patterns` warnings.
