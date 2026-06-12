# Research: sources/rust/src/tools/rustfmt/src/parse/parser.rs

## Purpose
This file wraps rustc parsing APIs for rustfmt. It builds parsers for file or text input, parses crates and module files, and normalizes parser failure into rustfmt-local error variants.

## Important APIs/data structures
`Directory` tracks module directory path and ownership. `ParserBuilder` collects `ParseSess` and `Input`. `Parser` wraps `rustc_parse::parser::Parser`. `ParserError` covers missing builder inputs, parser creation failure, parse failure, and parse panic.

## Control flow
`ParserBuilder::build` creates a rustc parser from a file or source string and emits diagnostics on parser construction failure. `parse_crate` parses the root crate and allows resettable errors from ignored files. `parse_file_as_module` catches panics, parses a module file, emits or resets diagnostics, and returns attrs, items, and inner span.

## Dependencies
It depends on rustc parser constructors, `rustc_expand::module` types, `ParseSess`, `Input`, rustc AST and attributes, and `StripTokens::ShebangAndFrontmatter`.

## Integration points
The formatting session uses `parse_crate` for initial AST construction, while `modules.rs` uses `parse_file_as_module` and `submod_path_from_attr` for recursive module resolution.

## Risks
This wrapper must track rustc parser API and diagnostic semantics. Panic handling, ignored-file reset behavior, and `#[path]` path normalization are critical to keeping rustfmt resilient.

## Test/build signals
Signals include parser unit/integration tests for stdin and file input, recursive module parsing, syntax errors in ignored files, parse panics, and Windows path handling.
