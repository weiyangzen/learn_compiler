# Research: sources/rust/src/tools/clippy/clippy_lints/src/loops/while_float.rs

## Purpose
This file implements `WHILE_FLOAT`, warning on `while` conditions that compare two floating-point expressions.

## Important APIs/Data Structures
The entry point is `check(cx, condition)`. Helper `is_float_type(cx, expr)` asks typeck results whether an expression type is floating point.

## Control Flow
The check matches a binary condition and requires both left and right operand types to be floating point. If so, it emits a lint on the condition span.

## Dependencies
It depends only on HIR expression matching, type checking results, and basic diagnostic emission.

## Integration Points
`loops/mod.rs` calls this for every `higher::While` condition after macro-expansion filtering in the outer pass.

## Risks
The lint intentionally does not analyze how the float changes in the loop body, so it may warn on comparisons that are acceptable by project policy. It is simple and has few implementation risks.

## Test/Build Signals
Tests should include float-vs-float comparisons, float-vs-int rejection, non-binary conditions, and common comparison operators.
