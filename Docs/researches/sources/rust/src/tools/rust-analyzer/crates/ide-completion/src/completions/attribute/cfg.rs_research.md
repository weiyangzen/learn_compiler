# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/completions/attribute/cfg.rs

## Purpose
This module completes `cfg` predicate keys and values inside configuration attributes.

## Important APIs/data structures
- `complete_cfg` is the entry point.
- Static metadata includes `CFG_CONDITION`, `KNOWN_ARCH`, `KNOWN_ENV`, `KNOWN_OS`, and `KNOWN_VENDOR`.
- Completion items use `SymbolKind::BuiltinAttr` and may insert quoted string values.

## Control flow
The function inspects the non-trivia token before the cursor to determine whether completion is after `key =`. If the previous key is known, it suggests relevant quoted values. For unknown keys it asks `ctx.krate.potential_cfg(ctx.db)` for observed configuration values. If no key context exists, it suggests available cfg keys from the crate plus built-in predicates `all`, `any`, and `not`, adding snippets for key-value predicates when snippet support exists.

## Dependencies
It depends on syntax token navigation (`AstToken`, `algo::non_trivia_sibling`, `Direction`, `Ident`) and HIR crate cfg metadata from `CompletionContext`.

## Integration points
`attribute.rs` calls this via `complete_known_attribute_input` for `cfg`-like attribute contexts. It feeds the shared `Completions` accumulator directly.

## Risks
Context detection is token-based and marked with a FIXME to move into analysis, so syntax edge cases can produce missed or misplaced completions. Built-in target lists must be updated as Rust target triples evolve. Quoted insert text assumes value position.

## Test/build signals
No inline tests are present. Coverage should come from attribute completion fixtures for cfg keys, known values, project cfg values, and snippets.
