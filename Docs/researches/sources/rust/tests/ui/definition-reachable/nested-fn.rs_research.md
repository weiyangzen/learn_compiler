# Research: sources/rust/tests/ui/definition-reachable/nested-fn.rs

## Purpose
This run-pass test checks that methods reachable through a macro-visible field access are considered reachable across crates.

## Important APIs/Data Structures
The test imports auxiliary crate `field_method_macro` and calls `field_method_macro::m!()`.

## Control Flow
`main()` expands the macro and asserts that the returned value is `33`.

## Dependencies
It depends on `aux-build:field-method-macro.rs`.

## Integration Points
This integrates macro expansion, private tuple field access, private method resolution, and reachability analysis.

## Risks
The filename/comment pairing is inverse to `field-method.rs`; the actual test behavior is determined by the aux-build crate.

## Test/Build Signals
Expected signal is run-pass with assertion result `33`.
