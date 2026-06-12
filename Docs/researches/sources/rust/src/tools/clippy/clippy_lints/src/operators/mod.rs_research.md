# Research: sources/rust/src/tools/clippy/clippy_lints/src/operators/mod.rs

## Purpose

Defines the combined Clippy `Operators` late lint pass and the lint declarations for a large family of operator-related lints.

## Important APIs/Data Structures

`Operators` stores `numeric_arithmetic::Context`, `verbose_bit_mask_threshold`, `modulo_arithmetic_allow_comparison_to_zero`, and `msrv`. `impl_lint_pass!` registers all operator lints. `Operators::new` reads configuration from `Conf`.

## Control Flow

`check_expr` dispatches binary expressions to specialized modules, handles assign-op and assignment forms, and tracks unary negation for float arithmetic. `check_expr_post`, `check_body`, and `check_body_post` delegate to `numeric_arithmetic::Context`. `macro_with_not_op` suppresses some equality/operator-reference checks for macro-generated unary-not operands.

## Dependencies

Depends on all sibling operator modules, `clippy_config::Conf`, MSRV support, rustc HIR expressions/bodies, and `LateLintPass` infrastructure.

## Integration Points

This is the integration hub for the operator lint subset. Adding a new operator lint usually requires a module declaration, lint declaration/registration, state in `Operators` if needed, and a dispatch call in `check_expr`.

## Risks

Dispatch ordering can affect duplicate diagnostics and suggestion quality. Some lints run inside expansion guards while others intentionally run on macro-expanded expressions.

## Test/Build Signals

Build signals catch missing lint registrations and stale module imports. UI tests across all operator lints exercise the dispatch matrix for binary, assign-op, assignment, unary, and body-enter/body-exit hooks.
