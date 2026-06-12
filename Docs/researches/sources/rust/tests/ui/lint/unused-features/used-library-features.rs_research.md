# Research: sources/rust/tests/ui/lint/unused-features/used-library-features.rs

## Purpose
Targets unused-code lint behavior, including warning placement, span selection, macro interactions, and machine-applicable suggestions. The source is expected to type-check/compile without diagnostics at the checked level. The filename topic is `used library features`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `use_error_iter`, `use_allocator_api`; lint attributes `deny(unused_features)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
Execution or checking centers on functions such as `use_error_iter`, `use_allocator_api`; many are compile-time fixtures rather than production entry points. Notable flow constructs include `for` loops.

## Dependencies
imports `std::alloc::Global`; feature gates or feature-like attributes `error_iter`, `feature`.

## Integration Points
UI test directives configure the compile mode and expected harness behavior. It integrates with rustc lint registration, lint-level resolution, and diagnostic suggestion machinery.

## Risks
Lint level interactions (`allow`, `warn`, `deny`, `forbid`, `expect`) are often the regression target.

## Test/Build Signals
directives: check-pass. no inline diagnostic annotations in this source.

## Source-Derived Notes
- Notable comments: Used library features.
- Lint/topic tokens seen in source: `unused`, `unused_features`.
