# Research: sources/rust-clippy/clippy_lints/src/booleans.rs

## Purpose

`booleans.rs` implements `NONMINIMAL_BOOL` and `OVERLY_COMPLEX_BOOL_EXPR`, simplifying boolean expressions and detecting likely logic bugs in expressions that can optimize away a term.

## Important APIs/Data Structures

The main pass is `NonminimalBool` with an `Msrv`. Important structures are `NonminimalBoolVisitor`, `Hir2Qmm`, `SuggestContext`, and `Stats`. It uses `quine_mc_cluskey::Bool` as the internal boolean algebra representation and `METHODS_WITH_NEGATION` for Option/Result method inversions.

## Control Flow

`check_fn` visits function bodies and `check_expr` catches inverted boolean operands in equality comparisons. The visitor converts `&&`, `||`, `!`, boolean literals, repeated terminals, and negated comparisons into QMC terms, limits expensive simplification to small expressions, generates simplifications and negated alternatives, compares terminal and operator stats, and emits either simplification suggestions or an `OVERLY_COMPLEX_BOOL_EXPR` warning when a term disappears. `simplify_not` also rewrites comparisons, double negations, closures, and methods such as `is_some`/`is_none`.

## Dependencies

Dependencies include Clippy config and source/suggestion helpers, `eq_expr_value`, `has_let_expr`, trait checks for `Ord`, rustc HIR visitors and expression types, lint levels, symbols, MSRV constants, and the `quine_mc_cluskey` crate.

## Integration Points

This pass is the broad boolean expression simplifier used alongside narrower bool comparison lints. It relies on late HIR and type information to avoid non-bool or non-`Ord` rewrites.

## Risks

Risks include exponential simplification cost, mitigated by an operator threshold and a 32-terminal limit. Some minimized expressions are not human-readable, so applicability is often unspecified. Macro expansions, let expressions in chains, never types, and source-text failures are guarded.

## Test/Build Signals

Build signals are successful linkage to `quine_mc_cluskey` and HIR visitor APIs. UI tests should cover De Morgan rewrites, repeated terms, logic-bug detection, method negations with MSRV gates, closures, comparisons requiring `Ord`, macro expansions, and large expressions skipped for cost.
