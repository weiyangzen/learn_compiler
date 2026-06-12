# Research: sources/rustfmt/src/parse/macros/mod.rs

## Purpose
This file contains shared parser utilities for macro bodies, including generic macro-argument parsing and expression parsing from token streams.

## Important APIs/Data Structures
`build_stream_parser` creates a rustc parser for macro arguments with forbidden recovery. `build_parser` adapts that to a `RewriteContext`. `ParsedMacroArgs` records parsed `MacroArg`s plus `vec![x; n]` and trailing-comma flags. `parse_macro_args` and `parse_expr` are the public helpers.

## Control Flow
`parse_macro_arg` clones the parser and tries expression, type, pattern, and item nonterminals in order. A successful clone replaces the original parser. `parse_macro_args` loops through comma-separated arguments for non-brace delimiters, recognizes reserved keyword arguments, handles `vec![expr; expr]` when bracket-forced, tracks trailing commas, and rejects unexpected tokens.

## Dependencies
It uses rustc AST tokenstream/parser APIs, `MacroArg`, and `RewriteContext`. Submodules provide specialized parsers for `cfg_if`, `cfg_match`, and `lazy_static`.

## Integration Points
Macro rewriting code uses these helpers to turn token streams into AST-like arguments that can be fed into normal rewrite logic and overflow list formatting.

## Risks
Parsing order affects ambiguous tokens. Diagnostics are canceled and reset on failed speculative parses, so caller fallback is essential. Brace-delimited macros currently return an empty parsed argument list from this path.

## Test/Build Signals
No tests are embedded. Signals should cover macro args as expressions, types, patterns, items, reserved keywords, trailing commas, `vec![x; n]`, forced brackets, and malformed token recovery.
