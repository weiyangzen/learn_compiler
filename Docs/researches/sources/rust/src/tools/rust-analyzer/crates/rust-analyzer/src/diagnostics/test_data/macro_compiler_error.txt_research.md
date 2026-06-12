# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/diagnostics/test_data/macro_compiler_error.txt

## Purpose
This expect fixture records diagnostics emitted for a compiler error reported through macro expansion. It verifies that rust-analyzer creates extra hint diagnostics at macro-related locations and connects them with related information.

## Important APIs/data structures
The output is a vector of `MappedRustDiagnostic` values with `lsp_types::Diagnostic` entries, `DiagnosticRelatedInformation`, hint severities, workspace file URLs, and no fixes. The messages include "Exact error occurred here", "Actual error occurred here", and "Error originated from macro call here".

## Control flow
The mapper receives a rustc diagnostic with an expansion stack. For each non-dummy expansion span distinct from the primary location, it emits a hint-level diagnostic at the macro call or origin and adds inverse related information. The primary diagnostic retains the original compiler error message and accumulates macro-call related information.

## Dependencies
This fixture depends on `map_rust_diagnostic_to_lsp` macro expansion traversal, `primary_location`, `location`, `is_dummy_macro_file`, and the debug representation of `lsp_types`. It is consumed by the `macro_compiler_error` test.

## Integration points
The file verifies integration between rustc macro span JSON and rust-analyzer's editor diagnostics. It ensures users can navigate from macro-generated diagnostics to both the exact generated-code origin and the macro call site.

## Risks
The behavior can regress if expansion traversal order changes, if dummy macro files are not skipped, or if related-information back references become inconsistent. The fixture has several diagnostics, so ordering changes in the mapper will also break the expectation.

## Test/build signals
Passing the associated unit test signals that macro-origin diagnostics still generate the intended hint diagnostics and related information graph.
