# Research: sources/rust/compiler/rustc_lint/src/lifetime_syntax.rs

## Purpose

`lifetime_syntax.rs` implements `MISMATCHED_LIFETIME_SYNTAXES`, a warn-by-default lint for function-like signatures where the same lifetime is shown with inconsistent syntax between inputs and outputs. It distinguishes named, elided, and hidden lifetime syntax and produces ordered suggestions for making related lifetimes visually consistent.

## Important APIs and Data Structures

- `MISMATCHED_LIFETIME_SYNTAXES`: lint declaration replacing the older `elided_named_lifetimes` name registered in `lib.rs`.
- `LifetimeSyntax`: late lint pass.
- `check_fn_like`: shared analysis for free functions, trait methods, and foreign functions.
- `LifetimeSyntaxCategory`: classifies a HIR lifetime as `Hidden`, `Elided`, or `Named`.
- `LifetimeSyntaxCategories<T>`: grouped storage for diagnostic spans and counts.
- `Info`: records a lifetime, its syntax category, and the HIR type containing it.
- `LifetimeInfoCollector`: visitor that walks unambiguous HIR types and reports categorized lifetimes.

## Control Flow

The pass hooks function bodies through `check_fn`, trait function declarations through `check_trait_item`, and foreign function declarations through `check_foreign_item`. `check_fn_like` exits if there are no inputs or no explicit return type. It first collects lifetime infos from the output type and groups them by `hir::LifetimeKind`. It then collects input lifetimes and attaches only those whose lifetime kind appears in the output map. For each lifetime group with at least one input and output, it checks whether all occurrences share the same syntax category; mismatches produce a diagnostic.

`emit_mismatch_diagnostic` gathers spans by category and builds up to four suggestion styles: convert all occurrences to an existing named lifetime, use the mixed idiom where references are implicit and paths are `'_`, convert all to implicit where allowed, or convert all to explicit anonymous `'_`. It orders suggestions by preferred idiom and avoids overlapping alternatives. Path suggestions are coalesced by HIR type and angle-bracket state so missing, empty, or full generic argument lists receive valid edits.

`LifetimeInfoCollector` walks type syntax, updating the current containing type as it recurses. It skips lifetime source/syntax combinations that do not participate in the lint.

## Dependencies

The file depends on HIR function declarations, lifetime syntax/source metadata, HIR type visitors, `FxIndexMap`, spans, `tracing::instrument`, late lint context emission, and diagnostic structs in `crate::lints`.

## Integration Points

`LifetimeSyntax` is registered in `lib.rs` as a builtin module late lint pass. The same crate root registers `elided_named_lifetimes` as a renamed lint pointing to `mismatched_lifetime_syntaxes`. Diagnostics flow through the late lint visitor in `late.rs`.

## Risks

The lint reasons over syntax for lifetimes that resolve to the same `LifetimeKind`; changes to HIR lifetime source classification can alter results. Suggestions are span-sensitive, especially for hidden path lifetimes and reference lifetime removal. The lint deliberately does not suggest every theoretically valid style, so suggestion ordering and overlap suppression are part of its user-facing behavior. Unsafe code examples make false negatives more important than in purely cosmetic syntax lints.

## Test/Build Signals

Build signals include successful late-pass registration and diagnostic construction. Behavioral tests should cover named-versus-elided references, hidden path lifetimes versus `'_`, named path lifetimes, outlives bounds and precise-capturing lifetimes, no-input and no-return suppression, foreign functions, trait methods, coalesced path generic suggestions, whitespace removal for `&'_ T`, and renamed-lint compatibility through `lib.rs`.
