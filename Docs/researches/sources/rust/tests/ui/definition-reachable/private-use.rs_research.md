# Research: sources/rust/tests/ui/definition-reachable/private-use.rs

## Purpose
This run-pass test verifies that private `use` statements can be used by exported declarative macros from an auxiliary crate.

## Important APIs/Data Structures
It imports `private_use_macro` and calls `private_use_macro::m!()`, which expands to a static reached through a private import.

## Control Flow
`main()` asserts that the macro result equals `57`.

## Dependencies
It depends on `aux-build:private-use-macro.rs`.

## Integration Points
The test connects cross-crate macro expansion, private import resolution, static reachability, and runtime assertion.

## Risks
If the auxiliary macro stops using the private import, this top-level test still passes but no longer covers the intended reachability path.

## Test/Build Signals
Expected signal is run-pass with assertion `57`.
