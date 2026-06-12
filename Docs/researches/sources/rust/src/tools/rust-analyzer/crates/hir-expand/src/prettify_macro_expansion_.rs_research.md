# Research: sources/rust/src/tools/rust-analyzer/crates/hir-expand/src/prettify_macro_expansion_.rs

## Purpose

This file wraps syntax-bridge macro expansion prettification. It inserts whitespace and replaces `$crate` tokens in expanded syntax with a source name that is more useful for users in the target crate.

## Important APIs/Data Structures

- `prettify_macro_expansion(db, syn, span_map, target_crate_id) -> SyntaxNode` is the only public API.
- A local `FxHashMap` caches replacement tokens by syntax context so repeated `$crate` tokens from the same macro context reuse the same decision.
- Replacement candidates are generated with `syntax::ast::make::tokens`.

## Control Flow

The function records the original syntax node's start offset because the syntax-bridge prettifier clones the subtree at offset zero. For each `$crate` token reported by syntax-bridge, it looks up the token's span context in the expansion span map, finds the outer macro expansion, then finds the macro definition crate. If the macro definition crate is the target crate, the replacement is `crate`; otherwise it prefers a dependency name from the target crate, then the macro crate's display name, and finally leaves `$crate` unchanged. When a replacement is selected, it clones the replacement token's parent subtree and returns a token of the same kind because rowan does not provide direct token subtree cloning.

## Dependencies

The file depends on `base_db::Crate`, `rustc_hash::FxHashMap`, `syntax_bridge::prettify_macro_expansion`, `syntax` tokens/nodes, local `ExpandDatabase`, `MacroCallId`, and `ExpansionSpanMap`.

## Integration Points

This function is re-exported by `hir_expand::lib` and is used by features that show macro expansions as readable Rust source. Its `$crate` rewrite integrates macro hygiene, crate dependency data, and syntax construction so displayed expansion code is more likely to be pasteable or understandable.

## Risks

The function expects `$crate` to come from a non-root syntax context and will panic if `outer_expn` is absent. Replacement is heuristic: dependency aliases and display names may not always match the user's intended import state. It also relies on span offsets staying aligned after syntax-bridge cloning. If the replacement remains `$crate`, it returns `None` to avoid ambiguous parent-token lookup.

## Test/Build Signals

Signals include macro expansion display tests, `$crate` rewriting cases across same-crate and dependency-crate expansions, and syntax-bridge integration builds. Failures typically appear as unreadable expansion output, incorrect crate names, or panics on unexpected span contexts.
