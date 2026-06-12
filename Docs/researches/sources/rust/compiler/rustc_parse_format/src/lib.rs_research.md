# Research: sources/rust/compiler/rustc_parse_format/src/lib.rs

## Purpose
This file implements parsing support for compiler format strings. It parses a format string into a stream of literal pieces and argument descriptors for normal formatting, inline assembly templates, and diagnostic attributes. It records spans and recovery suggestions for compiler diagnostics.

## Important APIs/Data Structures
- `ParseMode` selects `Format`, `InlineAsm`, or `Diagnostic` parsing rules.
- `Piece<'input>` is the iterator output: either `Lit(&str)` or `NextArgument(Box<Argument>)`.
- `Argument` stores position, position span, and `FormatSpec`.
- `FormatSpec` stores fill, alignment, sign, alternate, zero padding, debug hex, precision, width, type descriptor, and spans for diagnostics.
- `Position`, `Alignment`, `Sign`, `DebugHex`, and `Count` model argument addressing and formatting options.
- `ParseError` and `Suggestion` represent structured diagnostic output and fix suggestions.
- `Parser<'input>` holds mode, input, source-snippet span mapping, accumulated errors, implicit argument cursor, argument places, and line spans.

## Control Flow
`Parser::new` builds an `input_vec` that maps unescaped input characters back to source literal ranges when the original snippet is trusted. It validates raw-string snippets and ordinary string snippets, using `rustc_literal_escaper::unescape_str` for escaped strings; otherwise it falls back to approximate quote-offset spans and marks the input as not source-literal.

The `Iterator` implementation drives parsing. It emits literal pieces until `{` or `}`, treats `{{` and `}}` as escaped braces, parses single `{...}` with `argument`, and records unmatched-brace errors. `argument` parses an optional position, whitespace, then delegates to `format`, `inline_asm`, or `diagnostic` based on mode. Normal `format` parsing handles colon, fill/alignment, sign, alternate, zero pad, width, precision, debug hex, and type words. Error helpers add front-loaded suggestions for missing colons, unsupported field access, raw identifiers, Python-style debug or numeric grouping syntax, and reordered debug parameters.

## Dependencies
The file depends on `std::ops::Range`, `rustc_lexer` for identifier start/continue checks, `rustc-literal-escaper` for source-literal span reconstruction, and `rustc_index` only under tests on 64-bit targets. The crate-level `#![deny(unstable_features)]` enforces stable-compiler buildability.

## Integration Points
Consumers instantiate `Parser::new` and collect `Piece` values while inspecting `errors`, `arg_places`, `line_spans`, and `curarg`. Format macros use normal `Format` mode, inline assembly uses `InlineAsm` mode with template modifiers stored in `FormatSpec::ty`, and diagnostic attributes use `Diagnostic` mode where the text after `:` is retained as a descriptor without normal format modifiers.

## Risks
Span fidelity depends on the snippet exactly matching the unescaped input; proc macro respanning or concatenated inputs intentionally disable source-literal spans. Integer parsing stores counts as `u16`, so overflow is diagnosed but the wrapped value still advances parsing. Error recovery mutates the parser position while generating suggestions, so suggestion helpers must only run in contexts where consuming lookahead is safe. Mode differences are subtle: diagnostic mode intentionally accepts modifier-looking text as a raw descriptor.

## Test/Build Signals
Tests in `src/tests.rs` cover literals, escaped braces, invalid braces, positions, named arguments, raw strings, fill/alignment, counts, flags, mixed pieces, whitespace, inline assembly line spans, concatenated non-source snippets, and diagnostic-mode descriptors. A 64-bit test assertion checks `Piece<'_>` remains a reasonable size.
