# Research: sources/rust/src/tools/rust-analyzer/lib/line-index/src/lib.rs

## Purpose
This file implements `LineIndex`, a compact mapping between flat UTF-8 `TextSize` offsets and line/column coordinates. It also supports conversion between native UTF-8 columns and wide UTF-16/UTF-32 columns for editor and LSP interoperability.

## Important APIs/Data Structures
- `LineCol` stores zero-based line and UTF-8 column.
- `WideEncoding` currently supports `Utf16` and `Utf32`, with `measure` to count code units.
- `WideLineCol` stores zero-based line and wide-encoding column.
- Internal `WideChar` records multibyte character start/end offsets within a line and computes UTF-8 and wide lengths.
- `LineIndex` stores newline start offsets, a per-line map of wide characters, and total text length.
- Public methods include `new`, `line_col`, `try_line_col`, `offset`, `to_wide`, `to_utf8`, `line`, `lines`, and `len`.

## Control Flow
`LineIndex::new` calls `analyze_source_file`, which dispatches to SSE2, NEON, or generic scanning based on target architecture and runtime feature detection. Fast paths scan 16-byte chunks for ASCII newlines and fall back to generic decoding for multibyte bytes. The generic scanner records newline offsets and per-line multibyte character ranges. Lookup from offset to line uses `partition_point` over newline offsets, validates that the offset is not in the middle of a multibyte character, and returns `LineCol`. Wide conversion walks the line's recorded multibyte characters and adjusts columns by the UTF-8 versus wide-encoding length difference.

## Dependencies
The implementation depends on `text_size::{TextRange, TextSize}`, `nohash_hasher::IntMap`, standard architecture intrinsics for SSE2/NEON fast paths, and safe Rust string decoding in the generic path. Tests are in the sibling `tests.rs` module.

## Integration Points
This crate sits between rust-analyzer's internal UTF-8 text representation and client protocols that use line/column positions. LSP integrations typically need `to_wide`/`to_utf8`, while parser or text-edit code can use `line`, `lines`, and offset conversions.

## Risks
- `analyze_source_file` asserts the input length fits in `u32`; very large text is unsupported.
- SIMD code uses unsafe intrinsics and chunk-boundary carry logic for multibyte characters, so architecture-specific regressions are possible.
- `offset` does not itself validate that a column is inside the original text or on a character boundary; callers may need `try_line_col` after conversion.
- Wide conversion inside a character boundary can produce positions that clients may not expect if callers pass non-boundary columns.

## Test/Build Signals
`src/tests.rs` covers empty text, newlines, multibyte characters, chunk-boundary cases, wide conversion, every Unicode scalar value round trips, and line range queries. `cargo test -p line-index` is the primary validation signal, with architecture coverage important for SIMD paths.
