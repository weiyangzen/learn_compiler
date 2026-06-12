# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/diagnostics/test_data/rustc_incompatible_type_for_trait.txt

## Purpose
This fixture records the LSP mapping for rustc error `E0053`, an incompatible trait method type. It verifies that a spanless child note is appended to the main diagnostic message rather than becoming related information.

## Important APIs/data structures
The output is a single `MappedRustDiagnostic` for `/test/compiler/ty/list_iter.rs`, with error severity, rustc source, code `E0053`, rustc error-index URL, a multi-line message containing expected and found function types, and no fix.

## Control flow
`map_rust_child_diagnostic` sees a child diagnostic with no primary spans and returns `MessageLine`. `map_rust_diagnostic_to_lsp` appends that text to the root message and suppresses the primary span label to avoid duplicated text.

## Dependencies
The fixture depends on the flycheck diagnostic deserialization shape, `MappedRustChildDiagnostic::MessageLine`, `rustc_code_description`, and exact debug formatting. It is consumed by the `rustc_incompatible_type_for_trait` unit test.

## Integration points
This is a representative rustc type error flowing from flycheck to LSP. It verifies that useful note text survives even when rustc does not attach a span to the child message.

## Risks
If spanless notes are handled as hint diagnostics instead of message lines, the primary message would become less readable. Changes in rustc wording or type rendering can also alter the fixture.

## Test/build signals
The associated test passing confirms that rustc `E0053` keeps error severity, rustc code links, and spanless note text in the main diagnostic.
