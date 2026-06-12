# Research: sources/rust/compiler/rustc_attr_parsing/src/parser.rs

## Purpose
This file parses attribute token streams into structured meta-item parser nodes. It is an improved duplicate of older `rustc_ast::attr` parsing and provides typed access to paths, lists, name-value arguments, and literals.

## Important APIs/Data Structures
- `PathParser<P>` wraps AST paths and exposes segment, word, prefix, and display helpers.
- `ArgParser` represents no arguments, a parenthesized list, or `= literal`.
- `MetaItemOrLitParser` distinguishes nested meta items from literal list entries.
- `MetaItemParser` stores a parsed path and `ArgParser`.
- `NameValueParser` stores `=`, literal value, and value span.
- `MetaItemListParser` stores parsed comma-separated list entries.
- `AllowExprMetavar` controls whether macro expression metavariables are accepted.

## Control Flow
`ArgParser::from_attr_args` converts AST `AttrArgs` to structured forms, enforcing parenthesis delimiters for lists and converting name-value expressions to unsuffixed literals. `MetaItemListParserContext` drives recursive parsing: it parses literals first, otherwise parses paths with optional nested list or `= literal`, handles macro metavariables when allowed, and builds recovery-oriented diagnostics for invalid meta items.

## Dependencies
The file depends on rustc AST token, tokenstream, parser, pretty-printing, session parse, diagnostic, and span types. It uses `ShouldEmit` to decide whether parse failures are emitted, delayed, recoverable, or returned.

## Integration Points
`interface.rs` uses `ArgParser::from_attr_args` before invoking built-in attribute parsers. `context.rs` expectation helpers consume `ArgParser`, `MetaItemParser`, `MetaItemOrLitParser`, `MetaItemListParser`, and `NameValueParser`. Attribute-specific parsers rely on these wrappers for structured validation.

## Risks
Recovery policy is subtle: diagnostic attributes and `rustc_dummy` deliberately substitute empty lists on malformed syntax to allow later lints. Literal handling rejects suffixes and non-literal expressions, which affects `#[doc = include_str!(...)]` style cases depending on expansion phase. Macro metavariable support is intentionally limited and currently enabled for cfg predicates.

## Test/Build Signals
Important tests cover malformed meta item syntax, delimiter suggestions, suffixed literal rejection, byte/string literal handling, nested lists, macro metavariables in cfg, and parser behavior under `Recovery::Forbidden`.
