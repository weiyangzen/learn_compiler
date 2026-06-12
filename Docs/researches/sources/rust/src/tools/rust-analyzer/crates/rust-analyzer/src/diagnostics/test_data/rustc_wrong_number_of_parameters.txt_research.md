# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/diagnostics/test_data/rustc_wrong_number_of_parameters.txt

## Purpose
This fixture records rustc error `E0061` for a function call with too many parameters. It verifies mapping of a primary call-site diagnostic and a related definition span.

## Important APIs/data structures
The output contains a primary `MappedRustDiagnostic` with rustc code `E0061`, error severity, rustc error-index URL, and related information labelled "defined here". A second hint diagnostic represents that related span and back-references the original diagnostic.

## Control flow
The mapper emits the primary diagnostic at the call site in `compiler/ty/select.rs`, converts the labelled secondary span into related information, and emits the related span as a hint-level diagnostic.

## Dependencies
This fixture depends on secondary span handling in `diagnostic_related_information`, hint diagnostic emission in `map_rust_diagnostic_to_lsp`, and rustc code-description generation.

## Integration points
The behavior supports editor navigation from a call error to the function definition that explains the expected parameter count.

## Risks
If related spans stop being emitted as hint diagnostics, users may only see a link hidden in related information. Rustc wording or range changes can also alter the expected fixture.

## Test/build signals
The `rustc_wrong_number_of_parameters` unit test passing confirms call-site errors preserve definition related information and rustc `E0061` metadata.
