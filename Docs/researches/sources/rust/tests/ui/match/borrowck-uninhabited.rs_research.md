# Research: sources/rust/tests/ui/match/borrowck-uninhabited.rs

## Purpose
This UI test documents match expressions and pattern analysis for `borrowck-uninhabited.rs`. The file-level comments identify the scenario as: See: rust-lang/rust#146590 baseline this used to be accepted, even though it shouldn't. It belongs to the `match` slice of UI coverage and should be read as a regression test for the exact compiler phase behavior implied by the source and annotations.

## Important APIs/Data Structures
Declared symbols include functions: `both_inhabited`, `ref_uninhabited`, `single_variant`, `main`; enums: `Never`, `Single`. Important syntactic data under test: 6 `match` expression(s), 12 match/pattern arm marker(s).

## Control Flow
Execution or compilation reaches match scrutinees, arms, patterns, and guards; type checking, usefulness/exhaustiveness, and later MIR lowering validate the accepted control-flow shape. Entry points/functions present: `both_inhabited, ref_uninhabited, single_variant, main`.

## Dependencies
The test is largely self-contained and depends primarily on the standard prelude plus compiler builtins. Compiler subsystems involved: pattern typing, exhaustiveness, guards, borrow checking, range validation, and MIR lowering.

## Integration Points
Integrated through the Rust compiletest UI suite under `sources/rust/tests/ui/match`, where annotations and companion stderr/stdout files define the expected behavior.

## Risks
Diagnostic text, labels, and span placement are brittle because the test contains explicit `ERROR`/`WARN`/`HELP` expectations. Usefulness/exhaustiveness, pattern-typing, guard handling, or borrow-check changes can move the diagnostic to a different arm or phase.

## Test/Build Signals
Signals: 2 annotated diagnostic expectation(s). Source length is 56 line(s). Representative expected diagnostics mention: : cannot use `*x` because it was mutably borrowed; : cannot use `*x` because it was mutably borrowed.
