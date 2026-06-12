# Research: sources/rust/tests/ui/match/mismatched-types-in-match-7867.rs

## Purpose
This UI test documents match expressions and pattern analysis for `mismatched-types-in-match-7867.rs`. The file-level comments identify the scenario as: https://github.com/rust-lang/rust/issues/7867. It belongs to the `match` slice of UI coverage and should be read as a regression test for the exact compiler phase behavior implied by the source and annotations.

## Important APIs/Data Structures
Declared symbols include functions: `bar`, `main`; enums: `A`. Important syntactic data under test: 1 `match` expression(s), 2 match/pattern arm marker(s).

## Control Flow
Execution or compilation reaches match scrutinees, arms, patterns, and guards; type checking, usefulness/exhaustiveness, and later MIR lowering validate the accepted control-flow shape. Entry points/functions present: `bar, main`.

## Dependencies
The test is largely self-contained and depends primarily on the standard prelude plus compiler builtins. Compiler subsystems involved: pattern typing, exhaustiveness, guards, borrow checking, range validation, and MIR lowering.

## Integration Points
Integrated through the Rust compiletest UI suite under `sources/rust/tests/ui/match`, where annotations and companion stderr/stdout files define the expected behavior. Harness directives in this file include `dont-require-annotations: NOTE`.

## Risks
Diagnostic text, labels, and span placement are brittle because the test contains explicit `ERROR`/`WARN`/`HELP` expectations. Usefulness/exhaustiveness, pattern-typing, guard handling, or borrow-check changes can move the diagnostic to a different arm or phase.

## Test/Build Signals
Signals: 4 annotated diagnostic expectation(s). Source length is 18 line(s). Representative expected diagnostics mention: mismatched types; expected `(bool, bool)`, found `A`; expected tuple `(bool, bool)`; found enum `A`.
