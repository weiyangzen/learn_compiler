# Research: sources/rust/compiler/rustc_lint/src/if_let_rescope.rs

## Purpose

`if_let_rescope.rs` implements the `IF_LET_RESCOPE` future-incompatible lint for the Edition 2024 temporary lifetime change around `if let`. It detects `if let` scrutinees that create temporaries with significant destructors and warns that the destructor may run before the `else` block in Rust 2024. When spans are usable, it builds a multipart suggestion that rewrites an `if let` or `else if let` cascade into `match` expressions that preserve the older drop order.

## Important APIs and Data Structures

- `IF_LET_RESCOPE`: an allow-by-default lint marked as an Edition 2024 semantic future-incompatibility for `temporary-if-let-scope`.
- `IfLetRescope`: the `LateLintPass` state, currently holding a `HirIdSet` named `skip` so cascades and lowered `while let` expressions are not linted repeatedly.
- `probe_if_cascade`: walks an `if` / `else if` chain, records spans for diagnostics, and builds rewrite pieces.
- `FindSignificantDropper`: a HIR visitor that inspects the `if let` scrutinee for promoted temporaries with significant destructors.
- Diagnostic structs include `IfLetRescopeLint`, `IfLetRescopeRewrite`, `DestructorLabel`, `ConsequentRewrite`, `ClosingBrackets`, `AltHead`, and `SingleArmMatchBegin`.

## Control Flow

`check_expr` first exits for Rust 2024 spans or when the lint is globally known not to need running. It also skips the `if let` expression produced by `while let` lowering, because the synthetic `else { break; }` does not create the same observable semantic issue. Statement-position `if let` without `else` is also skipped.

For remaining expressions, `probe_if_cascade` follows the `if` and `else` chain. For each `if let` condition without recovery, it identifies the pattern, scrutinee, consequent boundary, and lifetime-end span. It calls `FindSignificantDropper::check_if_let_scrutinee`; if that visitor returns a significant drop location, the pass records destructor labels and prepares a lint. Suggestions are only produced when type ascription is absent and all relevant spans are usable for source rewriting. At the end, the first lintable `if` in the cascade receives a node span lint with accumulated labels and optional multipart `match` rewrite.

`FindSignificantDropper` treats the scrutinee and borrowed/autoref subexpressions as possible promoted temporaries. It avoids place expressions, block statements that introduce their own temporary scopes, `if` arms, match arms, and `DropTemps`. It uses `extract_component_with_significant_dtor` to find significant destructor components and returns early through `ControlFlow::Break`.

## Dependencies

This file depends on HIR visitor APIs, source-map span manipulation, type adjustments, destructor analysis from `rustc_middle::ty::significant_drop_order`, lint declarations from `rustc_session`, and diagnostic derive support from `rustc_macros`. It also uses `smallvec` for destructor type lists and `HirIdSet` to track expressions already covered.

## Integration Points

The pass implements `LateLintPass` and is registered in `lib.rs` as `IfLetRescope::default()` in `BuiltinCombinedModuleLateLintPass`. It relies on lint-level filtering through `tcx.lints_that_dont_need_to_run(())`, which is provided by `levels.rs`, and emits through the standard `tcx.emit_node_span_lint` path used by late lints.

## Risks

The main correctness risk is over- or under-approximating temporaries whose drop order changes. The visitor intentionally has conservative cases, including possible false positives on field/index moves and dynamic trait-object destructor labels. Rewrite risk is high because it edits multiple spans across cascades; the code gates suggestions on span usability, type-ascription absence, and whether braces are needed around a nested `match`. Changes to HIR lowering for `while let`, `if let`, or temporary scopes would need careful updates.

## Test/Build Signals

Build signals include successful compilation of the lint pass, diagnostic derives, and the `impl_lint_pass!` registration. Behavioral tests should cover Edition 2021 warnings, Edition 2024 suppression, `while let` suppression, statement `if let` without `else`, `else if let` cascades, macro/unusable spans, type ascription bailout, dynamic destructor labels, and machine-applicable rewrite output.
