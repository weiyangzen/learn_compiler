# Research: sources/rust/src/tools/clippy/clippy_lints/src/floating_point_arithmetic/mod.rs

## Purpose
Defines the `FloatingPointArithmetic` pass and the `IMPRECISE_FLOPS` and `SUBOPTIMAL_FLOPS` lints. It dispatches specific floating-point arithmetic patterns to child modules.

## Important APIs/Data Structures
The module declares child modules for `custom_abs`, `expm1`, `hypot`, `ln1p`, `log_base`, `log_division`, `mul_add`, `powf`, `powi`, and `radians`. `FloatingPointArithmetic` is a `LateLintPass`.

## Control Flow
`check_expr` returns immediately in const contexts because suggested methods are not const. For method calls on floating-point receivers in std-enabled crates, it dispatches by method name (`ln`, `log`, `powf`, `powi`, `sqrt`). For other expressions, it runs non-method pattern checks, with `radians` allowed even in no-std while std-dependent checks are gated.

## Dependencies
Uses `clippy_utils` const/no-std detection, diagnostic symbols, method resolution helpers, HIR expressions, and late lint APIs.

## Integration Points
Acts as the central registration and routing point for the floating-point arithmetic lint family.

## Risks
Dispatcher gating controls all child lints; an overly broad or narrow gate can suppress valid diagnostics or suggest unavailable methods.

## Test/Build Signals
Tests should verify const-context suppression, no-std behavior, method-name dispatch, floating-point receiver filtering, and that child lint suggestions fire only under the intended parent lint.
