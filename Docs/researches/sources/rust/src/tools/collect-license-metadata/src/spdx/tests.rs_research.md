# Research: sources/rust/src/tools/collect-license-metadata/src/spdx/tests.rs

## Purpose
Unit tests for the SPDX parser used by `collect-license-metadata`. The source currently has 134 lines and 4484 bytes, so this report treats the whole listed file as the research unit.

## Important APIs/Data Structures
Test functions cover single and compound license entries, multiline text blocks, multiple files, missing required fields, unterminated blocks, and empty documents. Named items include function `single_file_entry`, function `compound_license_expression`, function `single_line_text_block`, function `multi_line_text_block`, function `multiple_file_entries`, function `missing_license_is_an_error`, function `missing_copyright_is_an_error`, function `unterminated_text_block_is_an_error`, function `empty_document_returns_no_entries`.

## Control Flow
Each `#[test]` builds SPDX tag/value input, calls parser functions from the parent module, and asserts parsed output or error behavior.

## Dependencies
Uses `super::*` from `spdx/mod.rs` and Rust unit-test harness support.

## Integration Points
Runs as part of the `collect-license-metadata` crate test suite and guards the REUSE ingestion boundary.

## Risks
Parser changes can accidentally loosen missing-field validation or alter multiline handling; tests should be updated only when the SPDX contract intentionally changes.

## Test/Build Signals
`cargo test -p collect-license-metadata spdx` or the full crate test suite.
