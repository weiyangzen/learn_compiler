# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/completions/keyword.rs

## Purpose

This file contributes keyword completions for `for` and `where` in item contexts, with tests also covering broader keyword behavior routed through the completion system. Its production entry point is narrowly focused on completing syntax after items such as `impl`, `fn`, `struct`, `trait`, and related declarations.

## Important APIs/Data Structures

The only production API is `complete_for_and_where(acc, ctx, keyword_item)`. It receives the shared `Completions` accumulator, the current `CompletionContext`, and the `ast::Item` whose position admits keyword completion.

The function uses `acc.add_keyword_snippet(ctx, kw, snippet)` to create keyword completions with snippet insertion text. It pattern-matches `syntax::ast::Item` variants.

## Control Flow

The function builds a small local closure `add_keyword` and then matches the item under completion. For `Item::Impl`, it offers `for` only when the impl has a self type but no existing `for` token and no trait, which corresponds to converting an inherent-looking `impl Type` into `impl Trait for Type`. It always offers `where` in impl context.

For enums, functions, structs, traits, type aliases, and unions, it offers `where`. All other item kinds are ignored.

## Dependencies

The file depends on `syntax::ast::{self, Item}` for syntactic classification and on crate-local `CompletionContext` and `Completions` APIs for producing items. The tests depend on the shared test harness and `expect_test`.

## Integration Points

This producer is invoked by the higher-level completion dispatcher when `CompletionAnalysis` identifies a keyword item context. It complements other keyword producers that live outside this file, as shown by tests checking `else`, `await`, block-expression keywords, and semicolon handling.

The inserted snippets use `$0`, so they depend on `CompletionConfig::snippet_cap` indirectly through `add_keyword_snippet`.

## Risks

The `impl` heuristic is syntax-based. If parser recovery changes how incomplete impls are represented, `for` could be offered too often or not offered when needed. The file is also intentionally narrow, so broad keyword behavior tested here may regress elsewhere while this function remains unchanged.

## Test/Build Signals

Tests cover `for` completion in impl headers and non-impl block contexts, `where`-adjacent keyword behavior, `await` availability for `Future` and `IntoFuture`, `else` edit generation, and semicolon insertion after expression snippets. Focused validation should run the keyword completion tests in the `ide-completion` crate.
