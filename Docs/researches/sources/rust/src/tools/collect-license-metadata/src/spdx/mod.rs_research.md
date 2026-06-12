# Research: sources/rust/src/tools/collect-license-metadata/src/spdx/mod.rs

## Purpose
Parses the subset of SPDX tag/value documents emitted by REUSE into file-level license and copyright entries. The source currently has 102 lines and 3321 bytes, so this report treats the whole listed file as the research unit.

## Important APIs/Data Structures
Defines the parser entry point used by the reuse module plus helpers such as `resolve_multiline_value` and `build_file_entry`. It produces file entries containing path, license expression, and copyright text.

## Control Flow
The parser scans SPDX text blocks, resolves single-line and multiline values, accumulates fields for each file, validates required license/copyright fields, and returns structured entries or errors.

## Dependencies
Uses `anyhow::Error`; test coverage is in the sibling `spdx/tests.rs` module included with `mod tests`.

## Integration Points
Called by `reuse.rs` after invoking the external `reuse spdx` command. Its output feeds license interning and path-tree condensation.

## Risks
SPDX tag/value parsing is format-sensitive; missing field validation protects output correctness but can break if REUSE changes tag names or block delimiters. Multiline parsing must avoid swallowing following entries.

## Test/Build Signals
Covered by unit tests in `spdx/tests.rs`, including missing-field and multiline-block cases. `cargo test -p collect-license-metadata` is the key signal.
