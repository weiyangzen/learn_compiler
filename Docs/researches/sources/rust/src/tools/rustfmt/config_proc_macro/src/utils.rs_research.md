# Research: sources/rust/src/tools/rustfmt/config_proc_macro/src/utils.rs

## Purpose
This module provides small token-generation utilities shared by the config procedural macro implementation.

## Important APIs/Data Structures
`fold_quote` accumulates an iterator of generated token fragments into one `TokenStream`. `is_unit` identifies enum variants with `syn::Fields::Unit`. Under `debug-with-rustfmt`, `debug_with_rustfmt` pretty-prints generated tokens by piping them through rustfmt.

## Control Flow
`fold_quote` starts with an empty quoted stream and repeatedly appends the callback output. `debug_with_rustfmt` resolves the `RUSTFMT` environment variable or defaults to `rustfmt`, writes token text to the child's stdin, waits for output, and prints formatted Rust to stderr.

## Dependencies
It depends on `proc_macro2`, `quote`, `syn`, and, for debug builds, `std::process::Command` and `Stdio`.

## Integration Points
`item_enum.rs` uses `fold_quote` and `is_unit` heavily when generating match arms and lists. `lib.rs` calls `debug_with_rustfmt` behind the optional feature.

## Risks
`fold_quote` creates nested token concatenation and may be inefficient for very large iterators. Debug formatting panics on spawn/write/wait/UTF-8 failures and is unsuitable for production paths.

## Test/Build Signals
Macro expansion tests indirectly cover `fold_quote` and `is_unit`. The debug helper is only covered when the optional feature is enabled and rustfmt is available.
