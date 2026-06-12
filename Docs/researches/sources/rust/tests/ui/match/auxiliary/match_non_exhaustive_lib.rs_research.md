# Research: sources/rust/tests/ui/match/auxiliary/match_non_exhaustive_lib.rs

## Purpose
This UI test documents match expressions and pattern analysis for `match_non_exhaustive_lib.rs`, with emphasis on non_exhaustive pattern visibility and matching behavior. It belongs to the `match` slice of UI coverage and should be read as a regression test for the exact compiler phase behavior implied by the source and annotations.

## Important APIs/Data Structures
Declared symbols include enums: `E1`, `E2`.

## Control Flow
Execution or compilation reaches match scrutinees, arms, patterns, and guards; type checking, usefulness/exhaustiveness, and later MIR lowering validate the accepted control-flow shape. There is no substantial runtime entry point; the compile-time behavior is the test surface.

## Dependencies
The test is largely self-contained and depends primarily on the standard prelude plus compiler builtins. Compiler subsystems involved: pattern typing, exhaustiveness, guards, borrow checking, range validation, and MIR lowering.

## Integration Points
Integrated through the Rust compiletest UI suite under `sources/rust/tests/ui/match`, where annotations and companion stderr/stdout files define the expected behavior. Because this is an auxiliary crate, its integration point is another UI test that compiles it as support input rather than a standalone diagnostic check.

## Risks
Behavioral drift is most likely to appear as changed acceptance, changed runtime output, or changed compiletest normalization. Usefulness/exhaustiveness, pattern-typing, guard handling, or borrow-check changes can move the diagnostic to a different arm or phase.

## Test/Build Signals
Signals: default UI compiletest expectations. Source length is 6 line(s).
