# Research: sources/rust/tests/ui/match/match-float.rs

## Purpose
This UI test documents match expressions and pattern analysis for `match-float.rs`. The file-level comments identify the scenario as: Makes sure we use `==` (not bitwise) semantics for float comparison.. It belongs to the `match` slice of UI coverage and should be read as a regression test for the exact compiler phase behavior implied by the source and annotations.

## Important APIs/Data Structures
Declared symbols include functions: `check_f16`, `check_f32`, `check_f64`, `check_f128`, `main`. Important syntactic data under test: 24 macro invocation(s), 8 method-call shaped expression(s). Feature gates in play: `cfg_target_has_reliable_f16_f128`.

## Control Flow
Execution or compilation reaches match scrutinees, arms, patterns, and guards; type checking, usefulness/exhaustiveness, and later MIR lowering validate the accepted control-flow shape. Entry points/functions present: `check_f16, check_f32, check_f64, check_f128, main`.

## Dependencies
The test is largely self-contained and depends primarily on the standard prelude plus compiler builtins. Compiler subsystems involved: pattern typing, exhaustiveness, guards, borrow checking, range validation, and MIR lowering.

## Integration Points
Integrated through the Rust compiletest UI suite under `sources/rust/tests/ui/match`, where annotations and companion stderr/stdout files define the expected behavior. Harness directives in this file include `run-pass`; `compile-flags: --check-cfg=cfg(target_has_reliable_f16,target_has_reliable_f128)`.

## Risks
Behavioral drift is most likely to appear as changed acceptance, changed runtime output, or changed compiletest normalization. Usefulness/exhaustiveness, pattern-typing, guard handling, or borrow-check changes can move the diagnostic to a different arm or phase.

## Test/Build Signals
Signals: run-pass success, custom compile flags. Source length is 55 line(s).
