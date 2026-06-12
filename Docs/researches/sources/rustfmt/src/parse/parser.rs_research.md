# Research: sources/rustfmt/src/parse/parser.rs

## Purpose
This file wraps rustc parser construction and crate/module parsing for rustfmt. It normalizes input handling, parser diagnostics, panic recovery, and module file parsing.

## Important APIs/Data Structures
`Directory` stores a module directory path and rustc directory ownership. `Parser<'a>` wraps `rustc_parse::parser::Parser`. `ParserBuilder` requires `ParseSess` and `Input`. `ParserError` distinguishes missing builder fields, parser creation failure, parse error, and panic.

## Control Flow
`ParserBuilder::build` creates a raw parser from file or text input and emits any construction diagnostics. `Parser::parse_crate` parses a crate, accepts it if no errors remain, and may reset ignored-file errors. `parse_file_as_module` constructs a file parser with a parent span, parses module contents, catches panics, emits/cancels diagnostics, and maps outcomes to `ParserError`.

## Dependencies
It depends on rustc AST, attributes, parser creation APIs, diagnostics, token stripping, `Input`, and the local `ParseSess` wrapper.

## Integration Points
`modules.rs` uses `submod_path_from_attr` and `parse_file_as_module` during recursive module resolution. Top-level formatting uses `parse_crate` to obtain the AST.

## Risks
The code relies on rustc parser APIs and diagnostic behavior, which can shift with compiler updates. `catch_unwind` prevents parser panics from escaping but loses detailed error type. Resetting parse errors is tied to ignored-file logic in `ParseSess`.

## Test/Build Signals
No local tests are embedded. Signals include successful parsing from files/stdin text, parse errors in ignored vs non-ignored files, external module parsing, missing files, and panic handling.
