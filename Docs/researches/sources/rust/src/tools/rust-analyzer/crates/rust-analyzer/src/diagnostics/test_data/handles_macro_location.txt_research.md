# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/diagnostics/test_data/handles_macro_location.txt

## Purpose
This expect fixture records the mapped LSP output for an error whose rustc span involves macro location handling. It verifies that the final diagnostic appears at the workspace source location in `src/main.rs`.

## Important APIs/data structures
The file contains one `MappedRustDiagnostic` with an `lsp_types::Diagnostic`, `Range`, `Url`, rustc error code `E0277`, and a rustc error-index `CodeDescription`. There is no fix and no related information in the expected result.

## Control flow
The associated test feeds a rustc diagnostic with expansion information into the mapper. `primary_location` walks the expansion chain, avoids unsuitable macro-internal locations, and selects the source span at `/test/src/main.rs` with error severity.

## Dependencies
The fixture depends on `map_rust_diagnostic_to_lsp`, `primary_location`, `location`, `is_dummy_macro_file`, and rustc's span/expansion JSON shape. It is loaded through `expect_file!("./test_data/handles_macro_location.txt")`.

## Integration points
This expectation protects the user-facing behavior of diagnostics generated through macros. It sits at the boundary between rustc's expansion stack and LSP locations shown by clients.

## Risks
Macro expansion formats are historically fragile, and a rustc change can cause the mapper to choose a macro definition or dummy file instead of the invocation site. Incorrect path resolution would make the LSP URL point outside the workspace or to a non-existent file.

## Test/build signals
The associated `handles_macro_location` unit test passing indicates that a macro-originating type error maps to a reasonable primary source range and keeps the rustc error URL.
