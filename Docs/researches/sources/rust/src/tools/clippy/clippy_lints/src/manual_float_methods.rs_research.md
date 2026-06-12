# Research: sources/rust/src/tools/clippy/clippy_lints/src/manual_float_methods.rs

## Purpose
This file implements `MANUAL_IS_FINITE` and `MANUAL_IS_INFINITE`, detecting manual comparisons against positive and negative infinity and suggesting float classification methods.

## Important APIs/Data Structures
`ManualFloatMethods` stores MSRV configuration. `Variant` maps the recognized pattern to the correct lint and message. `is_not_const` determines whether the enclosing body is non-const or whether MSRV permits const float classification.

## Control Flow
`check_expr` matches a binary expression composed of two inner binary comparisons. It partitions the four operands into two local-variable expressions and two constant expressions, evaluates the constants, requires both locals to resolve to the same binding, and requires the constants to be `INFINITY` and `NEG_INFINITY` in either order. `||` with `==` maps to `is_infinite`; `&&` with `!=` maps to `is_finite`. It skips external/proc macro spans and emits method suggestions, noting that `is_finite` changes NaN handling and offering alternatives.

## Dependencies
It depends on constant evaluation, diagnostic-item/MSRV utilities, HIR binary operators, span source text, proc-macro detection, and rustc `DefKind`/constness metadata.

## Integration Points
Standalone late lint pass declaring two lints. It is configured by `Conf::msrv` for const-context support.

## Risks
The operand partitioning recognizes only simple local identifiers plus constants. `is_finite` is semantically different from `x != INF && x != NEG_INF` for NaN, so suggestions are `MaybeIncorrect`.

## Test/Build Signals
Tests should cover both infinity orders, `is_infinite` and `is_finite`, NaN note alternatives, const and non-const contexts, MSRV gating, macro/proc-macro suppression, and nonlocal or side-effectful operands.
