# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/fixture.rs

## Purpose
This file provides compact helpers for creating `Analysis` instances, positions, ranges, and annotation expectations from rust-analyzer test fixtures.

## Important APIs/Data Structures
- `file` returns `(Analysis, FileId)` for the first fixture file.
- `position` returns `(Analysis, FilePosition)` using a `$0` marker.
- `range` returns `(Analysis, FileRange)` from paired `$0` markers.
- `range_or_position` returns the raw `RangeOrOffset`.
- `annotations` returns analysis, marker position, and extracted annotated ranges/data.
- `annotations_without_marker` extracts annotations without requiring `$0`.

## Control Flow
Every helper parses a `ChangeFixture`, enables proc attribute macros on the database, applies the fixture change to an `AnalysisHost`, then converts fixture file IDs and markers into public IDE IDs/ranges. Annotation helpers read each fixture file text through `Analysis::file_text` and call `extract_annotations`.

## Dependencies
It depends on `test_fixture::ChangeFixture`, `test_utils::{RangeOrOffset, extract_annotations}`, and crate-level `Analysis`, `AnalysisHost`, `FileId`, `FilePosition`, and `FileRange`.

## Integration Points
Most `ide` crate tests use these helpers to avoid repeating host setup. Enabling proc attr macros here means tests for macro-sensitive IDE features get consistent behavior by default.

## Risks
Helpers panic when expected markers are missing or are the wrong range/offset shape, which is appropriate for tests but unsuitable for production code. Changes in fixture parsing or annotation syntax ripple through many tests.

## Test/Build Signals
This file has no direct tests; it is exercised indirectly by many `ide` crate test modules. Strong signals are successful `cargo test -p ide` runs and absence of fixture marker panics in feature-specific tests.
