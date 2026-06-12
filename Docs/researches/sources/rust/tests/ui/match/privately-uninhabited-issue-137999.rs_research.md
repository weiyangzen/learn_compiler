# Research: sources/rust/tests/ui/match/privately-uninhabited-issue-137999.rs

## Purpose
This UI test documents match expressions and pattern analysis for `privately-uninhabited-issue-137999.rs`, with emphasis on uninhabited types in pattern reachability and borrow checking. It belongs to the `match` slice of UI coverage and should be read as a regression test for the exact compiler phase behavior implied by the source and annotations.

## Important APIs/Data Structures
Declared symbols include functions: `f1`, `f2`, `main`; structs: `Internal`; enums: `Void`, `Test`. Important syntactic data under test: 3 `match` expression(s), 6 match/pattern arm marker(s), 2 macro invocation(s).

## Control Flow
Execution or compilation reaches match scrutinees, arms, patterns, and guards; type checking, usefulness/exhaustiveness, and later MIR lowering validate the accepted control-flow shape. Entry points/functions present: `f1, f2, main`.

## Dependencies
Explicit imports/extern crates: `m::Test`. Compiler subsystems involved: pattern typing, exhaustiveness, guards, borrow checking, range validation, and MIR lowering.

## Integration Points
Integrated through the Rust compiletest UI suite under `sources/rust/tests/ui/match`, where annotations and companion stderr/stdout files define the expected behavior. Harness directives in this file include `edition:2024`; `check-fail`. Edition-specific parsing is part of the integration contract.

## Risks
Diagnostic text, labels, and span placement are brittle because the test contains explicit `ERROR`/`WARN`/`HELP` expectations. Usefulness/exhaustiveness, pattern-typing, guard handling, or borrow-check changes can move the diagnostic to a different arm or phase.

## Test/Build Signals
Signals: edition-specific parsing, 2 annotated diagnostic expectation(s). Source length is 45 line(s). Representative expected diagnostics mention: cannot use `*x` because it was mutably borrowed; cannot use `*x` because it was mutably borrowed.
