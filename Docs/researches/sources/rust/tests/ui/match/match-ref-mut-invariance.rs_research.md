# Research: sources/rust/tests/ui/match/match-ref-mut-invariance.rs

## Purpose
This UI test documents match expressions and pattern analysis for `match-ref-mut-invariance.rs`. The file-level comments identify the scenario as: Check that when making a ref mut binding with type `&mut T`, the type `T` must match precisely the type `U` of the value being matched, and in particular cannot be some supertype of `U`. Issue. It belongs to the `match` slice of UI coverage and should be read as a regression test for the exact compiler phase behavior implied by the source and annotations.

## Important APIs/Data Structures
Declared symbols include functions: `bar`, `main`; structs: `S`. It contains 1 `impl` block(s), so trait or inherent implementation selection is part of the exercised structure. Important syntactic data under test: 3 `match` expression(s), 1 match/pattern arm marker(s).

## Control Flow
Execution or compilation reaches match scrutinees, arms, patterns, and guards; type checking, usefulness/exhaustiveness, and later MIR lowering validate the accepted control-flow shape. Entry points/functions present: `bar, main`.

## Dependencies
The test is largely self-contained and depends primarily on the standard prelude plus compiler builtins. Compiler subsystems involved: pattern typing, exhaustiveness, guards, borrow checking, range validation, and MIR lowering.

## Integration Points
Integrated through the Rust compiletest UI suite under `sources/rust/tests/ui/match`, where annotations and companion stderr/stdout files define the expected behavior.

## Risks
Diagnostic text, labels, and span placement are brittle because the test contains explicit `ERROR`/`WARN`/`HELP` expectations. Usefulness/exhaustiveness, pattern-typing, guard handling, or borrow-check changes can move the diagnostic to a different arm or phase.

## Test/Build Signals
Signals: 1 annotated diagnostic expectation(s). Source length is 16 line(s). Representative expected diagnostics mention: lifetime may not live long enough.
