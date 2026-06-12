# Research: sources/rust/src/tools/rustfmt/src/parse/macros/mod.rs

## Purpose
This file contains shared helpers for parsing macro token streams into expressions, types, patterns, items, keywords, and list-like macro argument structures.

## Important APIs/data structures
`build_stream_parser` and `build_parser` construct rustc parsers with macro argument mode. `parse_macro_arg` tries known nonterminal forms. `ParsedMacroArgs` records parsed arguments plus `vec![x; n]` and trailing-comma flags. `parse_macro_args` and `parse_expr` are exported helpers.

## Control flow
`parse_macro_arg` clones the parser for each candidate nonterminal, commits the clone only when parsing succeeds without diagnostics, and resets parser errors otherwise. `parse_macro_args` loops through delimited arguments, handling keywords, commas, item macros without commas, and the forced-bracket semicolon form.

## Dependencies
The file depends on rustc parser nonterminal APIs, token kinds, `MacroArg`, `RewriteContext`, and the `lazy_static`, `cfg_if`, and `cfg_match` submodules.

## Integration points
Macro rewriting and overflow formatting use these parsed `MacroArg`s to reuse normal expression/type/pattern/item formatting instead of raw token formatting.

## Risks
Candidate parsing order can affect ambiguous macro arguments. The parser clones and resets diagnostics aggressively, so subtle rustc diagnostic behavior changes can alter accepted inputs.

## Test/build signals
Important tests include expression/type/pattern/item macro args, reserved keyword arguments, trailing commas, `vec![expr; expr]`, brace-delimited macros, and malformed token streams.
