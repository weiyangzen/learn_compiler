# Research: sources/rust/src/tools/clippy/clippy_lints/src/unit_types/unit_cmp.rs

## Purpose
This helper implements `UNIT_CMP`, detecting comparisons of unit values, including direct binary comparisons and assert-equality macros.

## Important APIs/Data Structures
The entry point is `pub(super) fn check(cx, expr)`. It uses macro helpers `root_macro_call_first_node` and `find_assert_eq_args` for expanded assert macros.

## Control Flow
For macro-expanded expressions, it recognizes `assert_eq!`, `debug_assert_eq!`, `assert_ne!`, and `debug_assert_ne!`, extracts macro arguments, and lints if their type is unit and they are not explicit unit expressions. For non-expanded expressions, it checks binary comparison operators and lints when the left operand type is unit, reporting whether the comparison is always true or false.

## Dependencies
It depends on Clippy macro utilities, `is_unit_expr`, diagnostic names for assert macros, HIR binary operation kinds, and type checking.

## Integration Points
`unit_types/mod.rs` calls it on each expression before `unit_arg`.

## Risks
The non-macro branch checks the left operand type as representative of the comparison; type checking should ensure both sides are compatible, but unusual error-recovery cases could affect behavior. Macro detection depends on diagnostic names.

## Test/Build Signals
Tests should cover all comparison operators, explicit `()` suppression in macros, assert equality and inequality macros, debug variants, and macro expansions that should not match. Build risk is low to moderate around macro utility APIs.
