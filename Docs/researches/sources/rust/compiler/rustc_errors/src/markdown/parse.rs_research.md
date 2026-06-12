# Research: sources/rust/compiler/rustc_errors/src/markdown/parse.rs

## Purpose
This file implements the lightweight markdown parser for `MdStream`. It recognizes a constrained subset of markdown suitable for compiler help text and normalizes it into a stream that the terminal renderer can print predictably.

## Important APIs and data structures
The parser uses byte-pattern constants for markdown delimiters, a `REPLACEMENTS` table for text substitutions, `Parsed` and `ParseResult` aliases, `Context` to track top-level parsing and previous character class, `Prev` for newline/whitespace/escape/any state, and `ParseOpt` for simple delimiter parsing behavior. Important functions include `entrypoint`, `parse_recursive`, `parse_simple_pat`, `parse_codeinline`, `parse_codeblock`, `parse_heading`, list parsers, `parse_any_link`, `normalize`, `should_break`, `expand_plaintext`, `match_reflink`, and `trim_extra_ws`.

## Control flow
`entrypoint` trims input, parses recursively from top-block/newline context, then normalizes. `parse_recursive` scans bytes, attempts parser branches based on context and delimiters, flushes preceding plain text when a token is found, and otherwise advances one byte. Specialized parsers consume code fences, inline code, headings, unordered/ordered list items, anchors, inline links, reference links, and link definitions. `normalize` collects link definitions, expands text replacements and paragraph breaks, resolves reference links, removes comments and definitions, deduplicates or trims breaks, and inserts required line or paragraph breaks according to `should_break`.

## Dependencies
The file depends only on the local `MdStream` and `MdTree` types plus standard iteration/string utilities. It deliberately parses with byte slices and `str::from_utf8` on original UTF-8 input rather than allocating a separate token buffer.

## Integration points
`MdStream::parse_str` is the public caller. `term.rs` assumes normalized streams will not contain comments, link definitions, or unresolved reference links and treats those as unreachable. Tests include this file directly through `#[path = "tests/parse.rs"]`, allowing private parser functions to be tested.

## Risks
The parser is heuristic, byte-oriented, and intentionally limited. Escaping rules vary by parser; some patterns ignore escapes while others do not. `parse_heading` assumes whitespace after hashes and indexes after the heading marker, so malformed edge cases must keep matching guarded. Link resolution returns an empty link when a reference is missing. The replacement table includes Unicode substitutions, so output can differ from input bytes and terminal support matters.

## Test/build signals
`markdown/tests/parse.rs` covers delimiter parsing, comments, headings, inline and block code, links and link definitions, indented sections, paragraph breaks, wrapped emphasis, lists, code-at-line-start behavior, snake_case, trailing codeblock whitespace, and list-item leading whitespace. These tests are the main regression signal.
