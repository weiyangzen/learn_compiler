# Research: sources/rust/compiler/rustc_builtin_macros/src/format_foreign.rs

## Purpose
This file implements lightweight parsers and translators for non-Rust format syntaxes used as diagnostics hints in `format!`-family macros. It detects `printf`-style `%...` substitutions and shell-style `$...` substitutions and translates safe cases into Rust formatting placeholders.

## Important APIs/data structures
The public submodules are `printf` and `shell`. `printf::Substitution`, `printf::Format`, and private `printf::Num` model C-style substitutions, widths, precisions, and positional arguments. `shell::Substitution` models ordinal, named, and escaped shell references. Both modules expose `iter_subs` iterators and `Substitution::translate`. A private `strcursor::StrCursor` offers UTF-8-safe byte cursor operations.

## Control flow
`printf::iter_subs` repeatedly calls a hand-written state-machine parser that finds `%`, handles `%%`, and parses optional parameter, flags, width, precision, length, and type. `Format::translate` maps supported combinations to Rust placeholders and returns explanatory errors for unsupported flags or conversions. `shell::iter_subs` scans for `$`, handles `$$`, one-digit ordinals, and ASCII identifier names, translating them into `{...}` placeholders.

## Dependencies
The module depends only on `rustc_span::InnerSpan` for source-range reporting and its own cursor helper. It is consumed by `format.rs` when unused format arguments suggest that the user wrote printf or shell syntax instead of Rust format syntax.

## Integration points
`format.rs` calls `format_foreign::printf::iter_subs` first, then falls back to `shell::iter_subs` if no printf suggestions were found. Successful translations become multipart suggestions on the original format string, while unsupported translations become notes on individual foreign substitutions.

## Risks
The parsers are intentionally heuristic and must avoid overclaiming exact equivalence. `printf` flags such as space grouping, `*` width, and combined integer width/precision do not always map to Rust and are rejected or explained. Since positions are byte offsets into source strings, UTF-8 cursor correctness is important for reliable diagnostics.

## Test/build signals
Unit tests live in `format_foreign/printf/tests.rs` and `format_foreign/shell/tests.rs`; they cover escape parsing, substitution structure, iteration, and translation. UI tests in the formatting macro suite should cover integration into diagnostics.
