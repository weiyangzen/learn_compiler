# Research: sources/rust/tests/ui/lint/use-redundant/use-redundant.rs

## Purpose
Validates a focused compiler lint scenario and its diagnostics in the Rust UI test harness. The source is expected to type-check/compile without diagnostics at the checked level. The filename topic is `use redundant`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `baz`, `main`; structs `S`; modules `foo`, `m1`, `m2`; lint attributes `warn(unused_imports)`, `warn(redundant_imports)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. There is little dynamic control flow; the important behavior is in parsing, lint collection, type checking, or codegen of the declared items.

## Dependencies
imports `crate::foo::Bar`, `m1::*`, `m2::*`, `m1::S`.

## Integration Points
UI test directives configure the compile mode and expected harness behavior. Inline `//~` annotations bind diagnostics to specific spans in compiletest. It integrates with rustc lint registration, lint-level resolution, and diagnostic suggestion machinery.

## Risks
Diagnostic wording or span changes can require expectation updates even when compiler behavior remains correct. Lint level interactions (`allow`, `warn`, `deny`, `forbid`, `expect`) are often the regression target.

## Test/Build Signals
directives: check-pass. inline diagnostics: WARN=3.

## Source-Derived Notes
- Lint/topic tokens seen in source: `unused`, `unused_imports`, `redundant_imports`.
