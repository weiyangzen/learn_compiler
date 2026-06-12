# Research: sources/rust/src/tools/rustfmt/src/parse/macros/cfg_if.rs

## Purpose
This file parses `cfg_if!` macro bodies enough to extract `mod` items for recursive module resolution.

## Important APIs/data structures
`parse_cfg_if` is the exported entry point and returns parsed `ast::Item`s. `parse_cfg_if_inner` performs token-level parsing of `if #[cfg] { ... } else ...` branches.

## Control flow
`parse_cfg_if` wraps the inner parser in `catch_unwind` to avoid propagating rustc parser panics. The inner loop expects `if`, parses an attribute, opens a brace, parses items inside the branch, records only module items, closes the brace, and optionally advances through `else` or `else if`.

## Dependencies
It uses `build_stream_parser`, `ParseSess`, rustc token kinds, `rustc_parse::exp`, `parse_attribute`, and `parse_item`.

## Integration points
`modules/visitor.rs` calls this parser when it sees a `cfg_if!` macro so `modules.rs` can resolve module files hidden inside conditional macro branches.

## Risks
The parser implements a targeted grammar rather than full macro expansion. Unsupported shapes, malformed attributes, or branch forms can fail and cause module declarations to be skipped.

## Test/build signals
Tests should cover `if`, `else if`, and `else` branches, module declarations inside branches, invalid macro syntax, and attributes with custom `path` values.
