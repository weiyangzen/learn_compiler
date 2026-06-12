# Research: sources/rust/tests/ui/match/uninhabited-granular-moves.rs

## Purpose
This UI test documents match expressions and pattern analysis for `uninhabited-granular-moves.rs`. The file-level comments identify the scenario as: See rust-lang/rust#146590, as well as Zulip discussion: https://rust-lang.zulipchat.com/#narrow/channel/513289-t-patterns/topic/Question.20about.20patterns.20and.20moves/with/558638455 Whether pattern matching.... It belongs to the `match` slice of UI coverage and should be read as a regression test for the exact compiler phase behavior implied by the source and annotations.

## Important APIs/Data Structures
Declared symbols include functions: `test1`, `test2`, `test3`, `main`; enums: `Emp`, `Foo`. Important syntactic data under test: 6 `match` expression(s), 9 match/pattern arm marker(s).

## Control Flow
Execution or compilation reaches match scrutinees, arms, patterns, and guards; type checking, usefulness/exhaustiveness, and later MIR lowering validate the accepted control-flow shape. Entry points/functions present: `test1, test2, test3, main`.

## Dependencies
The test is largely self-contained and depends primarily on the standard prelude plus compiler builtins. Compiler subsystems involved: pattern typing, exhaustiveness, guards, borrow checking, range validation, and MIR lowering.

## Integration Points
Integrated through the Rust compiletest UI suite under `sources/rust/tests/ui/match`, where annotations and companion stderr/stdout files define the expected behavior.

## Risks
Diagnostic text, labels, and span placement are brittle because the test contains explicit `ERROR`/`WARN`/`HELP` expectations. Usefulness/exhaustiveness, pattern-typing, guard handling, or borrow-check changes can move the diagnostic to a different arm or phase.

## Test/Build Signals
Signals: 3 annotated diagnostic expectation(s). Source length is 47 line(s). Representative expected diagnostics mention: : use of partially moved value: `thefoo`; : use of partially moved value: `thefoo`; : use of partially moved value: `thefoo`.
