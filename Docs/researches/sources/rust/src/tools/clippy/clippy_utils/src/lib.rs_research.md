# Research: sources/rust/src/tools/clippy/clippy_utils/src/lib.rs

## Purpose

`lib.rs` is the root of the `clippy_utils` crate. It declares rustc-private dependencies and utility modules, re-exports selected helper APIs, defines the `extract_msrv_attr!` macro, and implements a broad lint-facing helper surface for HIR navigation, expression classification, type/context checks, span/token utilities, MSRV-aware feature gating, default/identity detection, use-site analysis, and suggestion path construction.

## Important APIs/data structures

- Public modules include `attrs`, `comparisons`, `consts`, `diagnostics`, `higher`, `macros`, `mir`, `msrvs`, `paths`, `source`, `sugg`, `sym`, `ty`, `usage`, and `visitors`.
- Re-exports from `hir_utils` expose `SpanlessEq`, `SpanlessHash`, `HirEqInterExpr`, `eq_expr_value`, `hash_expr`, `hash_stmt`, and comparison helpers.
- Binding and HIR helpers include `expr_or_init`, `find_binding_init`, `local_is_initialized`, `path_to_local_with_projections`, `get_parent_expr`, `get_enclosing_block`, and `hir_parent_with_src_iter`.
- Expression/type helpers include `is_none_expr`, `as_some_expr`, `is_unit_expr`, `is_default_equivalent`, `is_try`, `expr_requires_coercion`, `is_mutable`, `peel_blocks`, `peel_hir_expr_refs`, `peel_hir_ty_refs`, and `peel_hir_ty_options`.
- Capture and use-site structures include `CaptureKind`, `DefinedTy`, `ExprUseSite`, and `ExprUseNode`.

## Control flow

Most helpers are small predicates that pattern-match HIR and query `LateContext`, `TyCtxt`, typeck results, lang items, diagnostic items, or spans. More involved flows include `is_default_equivalent_call`, which resolves `Default::default` and constructor-like calls and may inspect MIR for equivalence; `can_move_expr_to_closure`, which walks expressions and patterns to detect unsafe captures, external breaks, returns, yields, inline asm, and partial moves; and `expr_use_sites`, which climbs parent HIR nodes while skipping value-forwarding wrappers to identify the node that consumes an expression value.

The file also includes control-flow helpers such as `is_never_expr`, which recursively tracks diverging expressions and semicolon requirements, and `potential_return_of_enclosing_body`, which climbs through blocks, arms, `if`, `match`, `return`, and `break` to decide whether an expression is directly returned. Token/span helpers tokenize source text with retained substrings, inspect comments or non-whitespace, and build spans for semicolon/comment-sensitive suggestions.

## Dependencies

This root module depends on many rustc internals: HIR nodes and visitors, type-check results, MIR bodies and rvalues, lint levels, lang items, diagnostic items, spans, lexer tokens, attributes, type adjustments, trait selection data, and type layout information. It uses internal modules such as `ast_utils`, `consts`, `higher`, `msrvs`, `res`, `source`, `ty`, and `visitors`, plus utility crates and rustc data structures such as `itertools`, `FxHashMap`, `UnindexMap`, `OnceLock`, and `Mutex`.

## Integration points

Clippy lint crates consume this file as the main utility surface. It centralizes fragile rustc queries so individual lints do not duplicate HIR, MIR, typeck, span, or MSRV logic. `extract_msrv_attr!` wires early lint passes into `MsrvStack`. Use-site APIs support diagnostics that need the destination type of an expression. `std_or_core`, no-std checks, relative path construction, and `get_path_from_caller_to_method_type` support suggestion text. Test and cfg helpers allow lints to suppress or specialize behavior in test contexts.

## Risks

The file encodes many assumptions about unstable rustc HIR, MIR, and typeck internals, so compiler changes can silently change lint behavior or break builds. Several helpers are approximations rather than full semantic analyses, including refutability, default equivalence, closure movement safety, use-site typing, coercion propagation, and identity-function detection. Some helpers are expensive because they traverse parents, query optimized MIR, perform const/type checks, or inspect trait predicates, so lint callers should use cheap filters first. Suggestion path generation can produce valid but non-minimal paths.

## Test/build signals

Useful signals include UI tests for option/result recognition, default replacement, closure capture and movement suggestions, identity closures, `?` desugaring, test/cfg filtering, no-std path selection, coercion-sensitive suggestions, never-expression handling, comment-preserving spans, and MSRV-gated `if let` chains. Build failures are likely when rustc changes HIR variants, MIR APIs, lint context fields, type adjustment kinds, lang item accessors, or span/lexer APIs.
