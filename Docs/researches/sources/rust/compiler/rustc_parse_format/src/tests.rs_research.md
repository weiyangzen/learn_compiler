# Research: sources/rust/compiler/rustc_parse_format/src/tests.rs

## Purpose
This file contains unit tests for `rustc_parse_format::Parser`. The tests validate how format strings are split into literal and argument pieces, how format specifications are represented, and how invalid input records parser errors.

## Important APIs/Data Structures
- `same` constructs a `Parser` in `ParseMode::Format`, collects `Piece` values, and compares them with expected output.
- `fmtdflt` returns the expected default `FormatSpec`.
- `musterr` verifies that parsing a string emits at least one `ParseError`.
- Expected values exercise `Piece::Lit`, `Piece::NextArgument`, `Argument`, `Position`, `FormatSpec`, `Count`, `Alignment`, `Sign`, and `ParseMode`.
- Tests instantiate `Parser::new` directly for source-literal span checks, inline assembly mode, concatenated snippets, and diagnostic mode.

## Control Flow
Simple tests call `same` with a format string and an expected `Piece` slice. Invalid tests call `musterr`, which advances the parser once and checks `errors`. More detailed tests build a parser, collect all pieces, then inspect parser side effects such as `errors[0].span`, `is_source_literal`, and `line_spans`.

The covered scenarios progress from literal brace escaping and malformed syntax to positions, named arguments, raw string span offsets, format type descriptors, fill/alignment, width and precision counts, flags, mixed literal/argument streams, whitespace-only implicit positions, inline assembly line spans, non-source concatenated snippets, and diagnostic attribute mode.

## Dependencies
The test module depends on `super::*` from `src/lib.rs` and imports `Piece::*`. It relies on the public parser data structures and parse modes from the same crate.

## Integration Points
These tests are the local executable specification for the parser API used by format macro expansion, inline assembly diagnostics, and diagnostic attributes. They confirm both iterator output and diagnostic metadata, including source snippet mapping behavior that downstream diagnostics depend on.

## Risks
The helper `same` always uses `ParseMode::Format`, so other modes require explicit tests and currently have narrower coverage. Many assertions pin exact byte spans, making them useful for diagnostics but sensitive to changes in snippet offset logic. `musterr` only checks that some error exists, not the exact diagnostic, for several invalid cases.

## Test/Build Signals
The file is a test target through `#[cfg(test)] mod tests` in `lib.rs`. Passing tests signal that parser output structures, default format specs, count handling, inline assembly line spans, diagnostic-mode descriptors, and basic error accumulation remain compatible.
