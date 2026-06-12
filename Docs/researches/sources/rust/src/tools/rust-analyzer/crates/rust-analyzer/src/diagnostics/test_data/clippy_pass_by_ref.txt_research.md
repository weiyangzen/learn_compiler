# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/diagnostics/test_data/clippy_pass_by_ref.txt

## Purpose
This expect fixture records the mapped LSP output for a Clippy `trivially_copy_pass_by_ref` warning. It validates that a scoped Clippy lint is surfaced as a warning from source `clippy`, with the scoped code reduced to `trivially_copy_pass_by_ref`.

## Important APIs/data structures
The fixture is the debug representation of `Vec<MappedRustDiagnostic>`. It includes `lsp_types::Diagnostic`, `DiagnosticRelatedInformation`, `CodeDescription`, `Range`, `Position`, `Url`, and optional `Fix` fields. The code description points to the Clippy lint documentation URL with fragment `trivially_copy_pass_by_ref`.

## Control flow
The source test in `flycheck_to_proto.rs` feeds Clippy JSON into `map_rust_diagnostic_to_lsp`. The mapper splits `clippy::trivially_copy_pass_by_ref`, maps the primary span in `compiler/mir/tagset.rs`, preserves the lint-level secondary span in `compiler/lib.rs`, and emits additional hint diagnostics for related information.

## Dependencies
This file depends on the exact debug formatting of `MappedRustDiagnostic`, `lsp_types`, and rust-analyzer's mapper behavior. It is consumed by `expect_file!("./test_data/clippy_pass_by_ref.txt")` in the non-Windows diagnostics mapper tests.

## Integration points
The fixture ties Clippy JSON diagnostics from flycheck to the editor-visible diagnostic stream. It also checks integration with code-description links, related information expansion, and the conversion of Clippy child diagnostics into hint-level diagnostics.

## Risks
Any change in rustc or Clippy diagnostic shape, debug formatting, code-description URL construction, or related-information emission will require updating this fixture. Because no fix is emitted in this expectation, changes to Clippy suggestion applicability could alter the output.

## Test/build signals
Passing the associated `clippy_pass_by_ref` unit test signals that Clippy lint source splitting, related spans, warning severity, and Clippy documentation links are stable.
