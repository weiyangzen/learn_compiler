# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/completions/use_.rs

## Purpose

This file completes paths inside `use` trees. It suggests module members, enum variants, crate roots, `self`, and selected unqualified imports while avoiding unstable, hidden, or already-imported items where appropriate.

## Important APIs/Data Structures

The entry point is `complete_use_path(acc, ctx, path_ctx, name_ref)`.

Key structures are `PathCompletionCtx`, `Qualified`, `ScopeDef`, `FxHashSet` for already imported names, and `Builder::from_resolution` for rendering scope definitions as completion items. It also uses `CompletionRelevance.is_name_already_imported`.

## Control Flow

For qualified paths with a resolved module, the function adds `super` as appropriate, conditionally adds `self` for grouped use trees, collects already imported simple names from the current use-tree list, and iterates the module scope. It filters out unstable or doc-hidden definitions, skips the current unknown name in cases like `use self::foo$0`, and marks already imported names in relevance.

If the qualifier resolves to an enum, enum variants are completed. Absolute use trees add crate roots only. Unqualified use trees complete modules and non-builtin enums as `Enum::`, then add colon-capable nameref keywords.

## Dependencies

The file depends on HIR scope resolution and attrs, syntax use-tree ASTs, symbol kinds, completion relevance, and local builder/rendering APIs.

## Integration Points

It is invoked when `PathKind::Use` is active. It works with `CompletionContext` stability and hidden-doc policies and uses the same path completion rendering as other producers.

## Risks

Use-tree syntax has many partial states, especially grouped imports and current-name recovery. Failing to track already imported names can produce noisy completions. Filtering built-in/prelude enums in unqualified use trees is policy-sensitive and may need adjustment if prelude behavior changes.

## Test/Build Signals

This file has no local tests, but cov marks indicate expected tests for avoiding the current use name, crate-root-only absolute use trees, unqualified selected names, and enum-qualified use trees. Broader `use` completion tests should validate stability/doc-hidden filtering and grouped import behavior.
