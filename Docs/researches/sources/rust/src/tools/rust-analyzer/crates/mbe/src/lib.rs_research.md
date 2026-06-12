# Research: sources/rust/src/tools/rust-analyzer/crates/mbe/src/lib.rs

## Purpose
This is the public façade for the `mbe` crate, which handles macro-by-example parsing and expansion. It exposes declarative macro parsing, expansion errors/results, macro call style metadata, and the bridge used to parse Rust fragments out of token-tree input.

## Important APIs and data structures
- `DeclarativeMacro` stores parsed `Rule`s and any definition parse error.
- `Rule` contains macro call style, LHS `MetaTemplate`, and RHS `MetaTemplate`.
- `ParseError`, `ExpandError`, `ExpandErrorKind`, and `CountError` define user-facing parse/expand failure categories.
- `ValueResult<T, E>` carries a value plus an optional error, allowing error-resilient expansion to continue with partial output.
- `DeclarativeMacro::parse_macro_rules` parses legacy `macro_rules!` rule lists.
- `DeclarativeMacro::parse_macro2` parses unstable `macro` syntax, supporting both simple and rule-list forms.
- `DeclarativeMacro::expand` delegates to the expander and returns expanded token trees plus matched arm index.
- `expect_fragment` invokes the parser crate prefix parser over token-tree input and advances the `TtIter` by consumed token trees.

## Control flow
Macro parsing loops over token-tree subrules, parses optional rule style, extracts LHS/RHS subtrees around `=>`, parses both into `MetaTemplate`s, and validates LHS repetitions. Expansion calls `expander::expand_rules`. Fragment parsing converts remaining token trees into parser input, walks parser output events, advances a token-tree cursor for consumed tokens, records parser errors, flattens back to the matched token-tree view, and advances the macro matcher iterator.

## Dependencies
The file depends on `tt` token-tree APIs, `span` edition/context types, `syntax_bridge::to_parser_input`, the external `parser` crate prefix parser, local `parser.rs` macro-template parser, and local expander modules. It conditionally imports either `ra_ap_rustc_lexer` or `rustc_lexer` depending on the `in-rust-tree` feature.

## Integration points
This crate is consumed by rust-analyzer macro expansion infrastructure. `MacroCallStyles` tells callers whether a declarative macro supports function-like, attribute, or derive invocation. `expect_fragment` is the central integration between macro matching and Rust grammar parsing.

## Risks
Definition parsing is intentionally manual and must stay compatible with rustc macro syntax. Validation only checks a focused empty-repetition hazard; other semantic macro errors may surface later. `expect_fragment` has a FIXME around `FloatSplit`, so token-tree cursor advancement for contextual float splitting is a known delicate area. `ValueResult` lets expansion proceed after errors, which improves IDE recovery but can hide secondary failures.

## Test/build signals
`mbe/src/tests.rs` exercises public parsing and expansion flows. Parser crate tests also matter because `expect_fragment` relies on parser output shape. Build signals include compiling with and without the `in-rust-tree` feature because lexer imports differ.
