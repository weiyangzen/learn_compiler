# Research: sources/rust/compiler/rustc_span/src/analyze_source_file.rs

## Purpose
This file scans source text to compute line-start byte positions and multi-byte UTF-8 character records for a `SourceFile`. It uses SIMD fast paths on supported architectures while preserving a generic UTF-8-aware fallback.

## Important APIs/Data Structures
`analyze_source_file(src)` returns `(Vec<RelativeBytePos>, Vec<MultiByteChar>)`. The lines vector starts optimistically with byte position 0 and records the byte after each newline, then removes that final position if it equals source length. `MultiByteChar` records the relative byte position and UTF-8 byte length for each non-ASCII character.

Private implementations include architecture dispatch, `analyze_source_file_sse2` for x86/x86_64, `analyze_source_file_lsx` for loongarch64, and `analyze_source_file_generic`.

## Control Flow
Dispatch selects SSE2 or LSX when runtime feature detection succeeds; otherwise it calls the generic scanner over the entire source. The SIMD implementations scan 16-byte chunks. Pure ASCII chunks use vector comparisons to find newline bytes quickly. Chunks containing any byte with the high bit set fall back to the generic decoder for that chunk. `intra_chunk_offset` carries overflow when a multi-byte character crosses a chunk boundary so the next chunk does not reprocess already decoded bytes.

The generic scanner walks bytes up to `scan_len`. It records `\n` as the next line start, decodes UTF-8 characters beginning at bytes >= 128, pushes their byte length, and returns overflow bytes read beyond `scan_len`.

## Dependencies
The file depends on surrounding `rustc_span` types imported through `super::*`, especially `RelativeBytePos` and `MultiByteChar`, plus architecture intrinsics from `std::arch` and `cfg_select!`.

## Integration Points
`SourceFile` construction uses this analysis to support line/column lookup and multi-byte character mapping in diagnostics and span handling. The sibling `tests.rs` module validates edge cases for line starts and multi-byte characters.

## Risks
SIMD and generic paths must produce identical results. Boundary handling around chunk edges and source tails is subtle, especially when a multi-byte character starts near byte 15 of a chunk. The function assumes valid UTF-8 because Rust source text is a `str`. Empty text must return no line starts after the final pop.

## Test/Build Signals
The local test module covers empty input, short/long newline scanning, multibyte characters, multibyte characters across chunk boundaries and tails, control characters, tabs, and combined line/multibyte offsets. Architecture-specific CI is needed to exercise SSE2 and LSX fast paths; generic behavior is covered everywhere.
