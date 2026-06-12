# Research: sources/rust/compiler/rustc_lint/src/interior_mutable_consts.rs

## Purpose

`interior_mutable_consts.rs` implements `CONST_ITEM_INTERIOR_MUTATIONS`, a warn-by-default lint for method or function calls that mutate an interior-mutable `const` item. Since const items are inlined at each use, calling a mutating method on them mutates a temporary rather than shared storage; the lint steers users toward `static` when persistent interior mutation is intended.

## Important APIs and Data Structures

- `CONST_ITEM_INTERIOR_MUTATIONS`: lint declaration with documentation focused on `Once`, atomics, and similar standard/core interior-mutable types.
- `InteriorMutableConsts`: late lint pass declared with `declare_lint_pass!`.
- `check_expr`: the only pass hook; it recognizes method-call and function-call shapes.
- Diagnostics use `ConstItemInteriorMutationsDiag` and `ConstItemInteriorMutationsSuggestionStatic` from `crate::lints`.

## Control Flow

`check_expr` first matches either `<receiver>.method(..)` or `function(&<receiver>, ...)`. It resolves the called method or function through type-check results or path resolution. The receiver must be a path resolving to a `const` or associated const, and the receiver must not have deref adjustments, because deref can represent arbitrary behavior such as thread-local access.

The lint then requires the callee to carry the `RustcShouldNotBeCalledOnConstItems` attribute. If method name, const name, and receiver type are available, it builds a diagnostic. When the const item is local and its visibility and declaration spans are suitable, it suggests replacing the item declaration with `static`; otherwise it falls back to a spanless static suggestion. The final diagnostic is emitted on the whole call expression.

## Dependencies

The file depends on HIR expression kinds, path resolution, item lookup, type adjustments, the `find_attr!` helper, late lint context APIs, and lint diagnostics generated in `crate::lints`.

## Integration Points

The pass is registered in `lib.rs` as `InteriorMutableConsts` in `BuiltinCombinedModuleLateLintPass`. It relies on attributes placed on mutating APIs, so the lint is data-driven by compiler-known method annotations rather than by structural interior-mutability analysis in this file.

## Risks

False positives are reduced by requiring the `RustcShouldNotBeCalledOnConstItems` attribute and by rejecting deref-adjusted receivers, but this also means the lint only covers annotated APIs. Suggestions are limited to local const items with usable spans; associated consts and external consts can warn without a direct declaration rewrite. Any change in method-call HIR shape, receiver adjustment semantics, or attribute naming can affect detection.

## Test/Build Signals

Build signals include successful late-pass registration and diagnostic type availability. Behavioral tests should cover direct method calls on consts, free/inherent function calls with `&CONST`, associated consts, local const-to-static suggestions, spanless suggestions for unusable spans, deref-adjusted receiver suppression, and non-annotated method suppression.
