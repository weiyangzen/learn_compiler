# Research: sources/rust/tests/ui/definition-reachable/field-method.rs

## Purpose
This run-pass test verifies that functions accessible through a field visible to an opaque macro are considered reachable by rustc.

## Important APIs/Data Structures
The test imports auxiliary crate `nested_fn_macro` and calls `nested_fn_macro::m!()`.

## Control Flow
`main()` asserts that the macro invocation returns `12`.

## Dependencies
It depends on `aux-build:nested-fn-macro.rs` despite the filename comment referencing field-method reachability.

## Integration Points
The file integrates cross-crate macro expansion, private nested function resolution, and reachability analysis.

## Risks
The comment and aux crate name do not match the file name's field-method wording; maintainers should preserve the actual aux-build relationship unless deliberately correcting test coverage organization.

## Test/Build Signals
Expected signal is run-pass with assertion `nested_fn_macro::m!() == 12`.
