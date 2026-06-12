# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/completions/attribute/macro_use.rs

## Purpose
This module completes macro names inside `#[macro_use(...)]` on an `extern crate` item.

## Important APIs/data structures
- `complete_macro_use` is the entry point.
- It consumes an optional `ast::ExternCrate` and existing import paths.
- Completion items use `SymbolKind::Macro`.

## Control flow
The function returns early unless completion is attached to an extern crate that resolves to a crate. It walks declarations from the resolved crate's root module, selects macros, skips names already listed in the attribute, and emits macro completion items.

## Dependencies
It depends on HIR module definitions and crate resolution through `ctx.sema.to_def`, plus syntax paths for duplicate detection.

## Integration points
`attribute.rs` invokes this from known-attribute-input completion for `macro_use`. It connects attribute argument completion to extern-crate resolution.

## Risks
Only root module declarations are considered, matching `macro_use` expectations but excluding nested macros. If extern crate resolution fails, completion silently does nothing. Duplicate filtering uses single-name paths.

## Test/build signals
No inline tests are present. Tests should cover resolved and unresolved extern crates, duplicate filtering, and non-macro declarations.
