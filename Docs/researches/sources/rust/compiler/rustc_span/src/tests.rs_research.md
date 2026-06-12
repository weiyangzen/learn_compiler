# Research: sources/rust/compiler/rustc_span/src/tests.rs

## Purpose
This file provides top-level rustc_span unit tests for `SourceFile` line lookup, newline normalization, span trimming, and normalized versus unnormalized source lengths.

## Important APIs/Data Structures
- `SourceFile::new`, `SourceFile::lines`, and `SourceFile::lookup_line` are tested with explicit offsets.
- `normalize_newlines` is tested for CRLF rewrite behavior and recorded normalized positions.
- `Span::new`, `Span::trim_end`, `Span::trim_start`, `SyntaxContext`, and `BytePos` are used for span range operations.
- `FileName::Anon`, `Hash64::ZERO`, and `SourceFileHashAlgorithm::Sha256` construct source files without real paths.

## Control Flow
`test_lookup_line` builds a source file with a nonzero `start_pos` and asserts relative line indices at boundaries. `test_normalize_newlines` runs a local `check` helper over multiple CR/LF combinations. `test_trim` constructs spans around an `other` span and exhaustively checks trimming behavior before, overlapping, containing, and after the other span while preserving the receiver's context. `test_unnormalized_source_length` verifies BOM/CRLF normalization changes stored length accounting.

## Dependencies
The tests import the parent crate module via `use super::*`. They depend on source-file construction, source hashing, span encoding, and syntax context APIs exposed by rustc_span.

## Integration Points
Line lookup and newline normalization feed source mapping and diagnostics. Span trimming is a general span utility used by diagnostics and parser recovery. Source length accounting matters for metadata, imported source, and reproducible hash behavior.

## Risks
- Boundary assertions are sensitive to whether positions are relative or absolute.
- Newline normalization must record CRLF collapse positions consistently with imported source handling.
- Span trimming intentionally returns `None` for fully consumed or non-overlapping-after cases, which can be subtle for diagnostics callers.

## Test/Build Signals
These functions are direct unit tests in rustc_span. They complement `source_map/tests.rs` by focusing on lower-level source-file and span helpers.
