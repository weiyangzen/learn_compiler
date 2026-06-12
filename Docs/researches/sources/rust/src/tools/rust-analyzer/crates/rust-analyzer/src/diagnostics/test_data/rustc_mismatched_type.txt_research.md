# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/diagnostics/test_data/rustc_mismatched_type.txt

## Purpose
This fixture records a simple rustc `E0308` mismatched-types diagnostic. It provides a baseline for primary-span mapping, rustc source attribution, and rustc error-index linking.

## Important APIs/data structures
The output is a single `MappedRustDiagnostic` with an `lsp_types::Diagnostic`, range in `/test/runtime/compiler_support.rs`, severity `Error`, code `E0308`, and message `mismatched types\nexpected usize, found u32`.

## Control flow
The associated test passes a rustc diagnostic with one primary span and no meaningful related spans or suggestions. The mapper converts that span directly into an LSP diagnostic and appends the primary span label to the message.

## Dependencies
The fixture depends on `map_rust_diagnostic_to_lsp`, `diagnostic_severity`, `location`, `rustc_code_description`, and the expected debug representation of `lsp_types`.

## Integration points
This expectation covers the common path for rustc diagnostics that do not involve macros, fixes, lint tags, or extra child spans.

## Risks
Because it is a baseline, accidental changes to source labeling, code-description generation, or line/column conversion would surface here. Rustc wording changes can alter the expected message.

## Test/build signals
The `rustc_mismatched_type` unit test passing indicates the basic rustc error conversion path remains stable.
