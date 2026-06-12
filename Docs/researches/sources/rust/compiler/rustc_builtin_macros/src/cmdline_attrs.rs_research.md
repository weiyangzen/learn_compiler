# Research: sources/rust/compiler/rustc_builtin_macros/src/cmdline_attrs.rs

## Purpose
Injects crate-level attributes supplied from the command line through `-Z crate-attr` into the parsed crate root.

## Important APIs/Data Structures
- `inject` mutates `ast::Crate.attrs`.
- It wraps each raw attribute string as `#![...]` and parses it as an inner attribute.
- Uses `source_str_to_stream`, `parse_in`, and `InnerAttrPolicy::Permitted`.

## Control flow
For each raw attribute string, `inject` creates synthetic source text and filename metadata, tokenizes it, parses a single permitted inner attribute, emits any diagnostics from tokenization/parsing, and appends successful attributes to the crate.

## Dependencies
Depends on `rustc_ast`, `rustc_parse`, `rustc_session::parse::ParseSess`, `rustc_span::FileName`, and rustc diagnostics.

## Integration points
Runs early enough to affect crate attributes as if they appeared in the source file. It integrates command-line unstable flags with the parser and crate AST.

## Risks
Synthetic source names and spans must make diagnostics understandable. Only valid inner crate attributes should be accepted. Continuing after parse errors is intentional so multiple command-line attributes can all be diagnosed.

## Test/build signals
Tests should exercise valid injected attributes, malformed command-line attributes, multiple attributes with mixed success, and diagnostic filenames/spans for `-Z crate-attr` input.
