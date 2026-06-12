# Research: sources/rust/tests/ui/match/match-pattern-field-mismatch-2.rs

## Purpose
This UI test documents match expressions and pattern analysis for `match-pattern-field-mismatch-2.rs` and locks in diagnostics such as expected tuple struct or tuple variant, found unit variant `Color::NoColor`. It belongs to the `match` slice of UI coverage and should be read as a regression test for the exact compiler phase behavior implied by the source and annotations.

## Important APIs/Data Structures
Declared symbols include functions: `main`, `foo`; structs: `or`; enums: `Color`. Important syntactic data under test: 1 `match` expression(s), 3 match/pattern arm marker(s).

## Control Flow
Execution or compilation reaches match scrutinees, arms, patterns, and guards; type checking, usefulness/exhaustiveness, and later MIR lowering validate the accepted control-flow shape. Entry points/functions present: `main, foo`.

## Dependencies
The test is largely self-contained and depends primarily on the standard prelude plus compiler builtins. Compiler subsystems involved: pattern typing, exhaustiveness, guards, borrow checking, range validation, and MIR lowering.

## Integration Points
Integrated through the Rust compiletest UI suite under `sources/rust/tests/ui/match`, where annotations and companion stderr/stdout files define the expected behavior.

## Risks
Diagnostic text, labels, and span placement are brittle because the test contains explicit `ERROR`/`WARN`/`HELP` expectations. Usefulness/exhaustiveness, pattern-typing, guard handling, or borrow-check changes can move the diagnostic to a different arm or phase.

## Test/Build Signals
Signals: 1 annotated diagnostic expectation(s). Source length is 17 line(s). Representative expected diagnostics mention: expected tuple struct or tuple variant, found unit variant `Color::NoColor`.
