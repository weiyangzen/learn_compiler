# Research: sources/rust/src/tools/rust-analyzer/lib/line-index/src/tests.rs

## Purpose
This file contains unit tests for `line-index`, validating newline indexing, multibyte character tracking, UTF-8 to wide-column conversion, offset round trips, and line range extraction.

## Important APIs/Data Structures
- The local `test!` macro builds focused cases from input text, expected newline offsets, and expected `WideChar` ranges.
- Tests exercise `LineIndex::new`, `try_line_col`, `line_col`, `offset`, `to_wide`, `to_utf8`, and `line`.
- Expected data uses `TextSize`, `LineCol`, `WideLineCol`, `WideEncoding`, and internal `WideChar`.
- `test_every_chars` uses `oorandom` to shuffle a broad character set including newlines.

## Control Flow
Macro-generated tests instantiate `LineIndex`, compare collected newline offsets, flatten the per-line wide-character map, and assert exact expected ranges. Specific tests check conversion for Chinese text, UTF-16 width reduction, and line range results. The exhaustive character test shuffles Unicode scalar values with inserted newlines, then walks every character index to verify offset lookup, line/column lookup, and UTF-16/UTF-32 round trips.

## Dependencies
The tests depend on private module access to `LineIndex` internals through `cfg(test)`, `text_size::TextRange`, and the `oorandom` dev dependency declared in `Cargo.toml`. They exercise implementation paths in `lib.rs`.

## Integration Points
These tests protect the conversion behavior that downstream LSP and IDE layers rely on. They are especially relevant to editor clients because LSP positions commonly use UTF-16 columns while rust-analyzer internals use UTF-8 offsets.

## Risks
- Architecture fast paths need coverage on the relevant CPU targets; generic behavior alone may not catch SIMD-specific mistakes.
- The exhaustive character test uses a randomized order, so failures may be less immediately reproducible unless the generated seed is captured externally.
- The tests compare private internal representation, which is useful for precision but can make benign representation changes require test updates.

## Test/Build Signals
Run `cargo test -p line-index`. Passing tests signal correct newline collection, multibyte tracking, chunk-boundary handling, wide encoding conversion, offset round trips, and line range behavior.
