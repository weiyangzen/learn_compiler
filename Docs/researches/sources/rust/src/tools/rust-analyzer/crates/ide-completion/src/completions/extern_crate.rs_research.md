# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/completions/extern_crate.rs

## Purpose
This module completes crate names in `extern crate` declarations.

## Important APIs/data structures
- `complete_extern_crate` is the entry point.
- It uses HIR `Name`, scope-provided `extern_crate_decls`, and `extern_crates`.
- Items are rendered as `SymbolKind::CrateRoot` completion items.

## Control flow
The function collects already imported extern crate declarations, iterates visible extern-prelude crates from scope, skips names already declared, builds crate-root completion items, attaches crate documentation when available, and adds them to the accumulator.

## Dependencies
It depends on HIR scope crate information, documentation through `HasDocs`, and shared completion item construction.

## Integration points
`completions.rs` calls this for `NameRefKind::ExternCrate`. It is specific to extern crate syntax and does not participate in normal use-path completion.

## Risks
Duplicate suppression is name-based. Only crates exposed through the current scope's extern prelude are suggested, so workspace or dependency resolution changes affect output. Documentation lookup depends on the resolved root module.

## Test/build signals
Inline tests verify completing available extern-prelude crates and suppressing an already imported crate.
