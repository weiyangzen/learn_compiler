# Research: sources/rust/compiler/rustc_hir_typeck/src/_match.rs

## Purpose

This file type-checks `match` expressions and related `if`/`if let` coercion diagnostics. It determines scrutinee type, checks patterns and guards, coerces arm bodies to a common result type, tracks divergence, and produces targeted mismatch suggestions.

## Important APIs and Data Structures

- `FnCtxt::check_expr_match` is the main match-expression checker.
- `FnCtxt::demand_scrutinee_type` chooses how strictly to type the scrutinee, especially when arms contain explicit `ref` bindings.
- `CoerceMany` computes the common arm result type.
- `Diverges` tracks unreachable or always-diverging control flow.
- `if_fallback_coercion`, `explain_if_expr`, `maybe_get_coercion_reason`, and `if_cause` support missing-`else` and branch coercion diagnostics.
- `return_position_impl_trait_from_match_expectation` detects RPIT expectation contexts for better arm diagnostics.
- `arms_contain_ref_bindings` scans arm patterns for explicit reference bindings.

## Control Flow

`check_expr_match` first computes the scrutinee type, marking an arm-less match as diverging and returning `!`. For non-empty matches it warns if the scrutinee already diverges, resets divergence while checking arms, gathers pattern locals, and checks each top-level pattern against the scrutinee type before checking bodies.

The body pass resolves the expected type for branch checking, initializes `CoerceMany`, checks guards as `bool`, checks each arm body with the expected branch type, and feeds each result into coercion with detailed `ObligationCauseCode`. It keeps recent non-diverging arm spans for diagnostics and updates overall divergence to reflect scrutinee divergence or all arms diverging.

The if-expression helpers force missing `else` branches to `()`, explain why, and sometimes suggest converting irrefutable `if let` into a plain `let`.

## Dependencies

The file depends on HIR expression, pattern, arm, and match-source types; `rustc_middle::ty`; trait obligation cause types; `rustc_hir_pretty::ty_to_string`; local modules for coercion, local gathering, expectations, and divergence; and diagnostic types from `rustc_errors`.

## Integration Points

Expression checking calls `check_expr_match` for HIR match nodes and uses the helper APIs for desugared `if` forms. Pattern checking, local gathering, coercion, return coercion, RPIT diagnostics, and unreachable-code warning machinery all intersect here.

## Risks

Scrutinee coercion must be restricted when reference bindings require precise place types; otherwise pattern binding semantics can be wrong. Arm coercion diagnostics depend on tracking prior non-diverging arms accurately. Missing-else suggestions use syntactic approximations for irrefutability and may be conservative. RPIT detection assumes identity arguments for the parent generics.

## Test/Build Signals

Signals include UI tests for match arm type mismatches, missing `else` errors, unreachable arms after diverging scrutinees, semicolon-removal suggestions in tail matches, `if let` irrefutability suggestions, and RPIT-in-match diagnostic notes. Successful typeck builds confirm trait obligation cause construction still compiles.
