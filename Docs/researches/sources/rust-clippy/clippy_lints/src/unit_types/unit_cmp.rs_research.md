# Research: sources/rust-clippy/clippy_lints/src/unit_types/unit_cmp.rs

## Purpose
Implements `UNIT_CMP`, warning on comparisons and assert macros involving unit values.

## Important APIs/Data Structures
`check` is the sole entry point.

## Control Flow
For macro expansions, it identifies assert-eq/ne macros, extracts arguments, skips explicit unit literals, and lints when the compared type is unit. For normal binary expressions, it lints comparison operators whose left operand is unit and reports the constant result.

## Dependencies
Uses Clippy macro helpers, `is_unit_expr`, rustc binary operator kinds, typeck results, diagnostic names, and `span_lint`.

## Integration Points
Called from `unit_types/mod.rs` before `unit_arg` in expression checks.

## Risks
Macro argument extraction must distinguish explicit `()` from accidental unit-producing blocks. Binary check relies on left operand type because comparison operands share type.

## Test/Build Signals
Test `==`, `!=`, ordering comparisons, `assert_eq!`, `assert_ne!`, debug asserts, explicit `()`, semicolon blocks, and macro/non-macro spans.
