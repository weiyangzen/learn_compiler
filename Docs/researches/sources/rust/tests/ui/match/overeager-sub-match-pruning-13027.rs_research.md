# Research: sources/rust/tests/ui/match/overeager-sub-match-pruning-13027.rs

## Purpose
This UI test documents match expressions and pattern analysis for `overeager-sub-match-pruning-13027.rs`. The file-level comments identify the scenario as: ! Regression test for https://github.com/rust-lang/rust/issues/13027 Tests that match expression handles overlapped literal and range properly in the presence of guard function.. It belongs to the `match` slice of UI coverage and should be read as a regression test for the exact compiler phase behavior implied by the source and annotations.

## Important APIs/Data Structures
Declared symbols include macros: `is`; functions: `val`, `main`, `lit_shadow_range`, `range_shadow_lit`, `range_shadow_range`, `multi_pats_shadow_lit`, `multi_pats_shadow_range`, `lit_shadow_multi_pats`, `range_shadow_multi_pats`, `misc`; enums: `Foo`. Important syntactic data under test: 22 `match` expression(s), 70 match/pattern arm marker(s), 21 macro invocation(s).

## Control Flow
Execution or compilation reaches match scrutinees, arms, patterns, and guards; type checking, usefulness/exhaustiveness, and later MIR lowering validate the accepted control-flow shape. Entry points/functions present: `val, main, lit_shadow_range, range_shadow_lit, range_shadow_range, multi_pats_shadow_lit`.

## Dependencies
The test is largely self-contained and depends primarily on the standard prelude plus compiler builtins. Compiler subsystems involved: pattern typing, exhaustiveness, guards, borrow checking, range validation, and MIR lowering.

## Integration Points
Integrated through the Rust compiletest UI suite under `sources/rust/tests/ui/match`, where annotations and companion stderr/stdout files define the expected behavior. Harness directives in this file include `run-pass`.

## Risks
Behavioral drift is most likely to appear as changed acceptance, changed runtime output, or changed compiletest normalization. Usefulness/exhaustiveness, pattern-typing, guard handling, or borrow-check changes can move the diagnostic to a different arm or phase.

## Test/Build Signals
Signals: run-pass success. Source length is 181 line(s).
