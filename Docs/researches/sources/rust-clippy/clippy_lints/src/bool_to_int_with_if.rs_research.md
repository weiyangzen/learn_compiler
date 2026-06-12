# Research: sources/rust-clippy/clippy_lints/src/bool_to_int_with_if.rs

## Purpose

`bool_to_int_with_if.rs` implements `BOOL_TO_INT_WITH_IF`, identifying `if cond { 1 } else { 0 }` and inverse forms that convert bools to integers.

## Important APIs/Data Structures

The pass is `BoolToIntWithIf`. The helper `as_int_bool_lit` recognizes block expressions whose tail is an integer literal `0` or `1`. The lint uses `higher::If`, `Sugg`, const-context checks, and comment detection.

## Control Flow

`check_expr` requires a non-expanded if expression with both then and else branches, both branches recognized as opposite integer boolean literals, and a non-const context. It derives the output type from the then branch, optionally negates the condition when the true/false mapping is inverted, suggests `<ty>::from(condition)`, and notes `as` and `.into()` alternatives.

## Dependencies

Dependencies include Clippy diagnostics, suggestion utilities, higher-level HIR helpers, const-context helpers, `is_else_clause`, `span_contains_comment`, rustc HIR expression types, and `Applicability`.

## Integration Points

This is a focused pedantic lint in the late expression pass set. It integrates with type checking to print the numeric target type in suggestions.

## Risks

Risks include const contexts where `From` may not be available as const, comments inside the replaced span, and `else if` formatting, all handled by gating or reduced applicability.

## Test/Build Signals

Build signals are successful standalone lint pass registration. Tests should cover normal and inverted branches, else-clause wrapping, comments, const/static contexts, branch literals other than 0/1, and macro-expanded inputs.
