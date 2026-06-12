# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/diagnostics/test_data/rustc_unused_variable.txt

## Purpose
This fixture records the default mapping for rustc's `unused_variables` warning. It verifies warning severity, the `Unnecessary` tag, related help text, and a machine-applicable quick fix.

## Important APIs/data structures
The output contains a primary `MappedRustDiagnostic` and a hint diagnostic for the help span. The hint carries a `Fix` with an `lsp_ext::CodeAction`, `SnippetWorkspaceEdit`, `TextEdit`, and replacement text `_foo`.

## Control flow
The mapper handles a root warning with code `unused_variables`, adds the `Unnecessary` diagnostic tag, appends the spanless `#[warn(unused_variables)]` note to the message, converts the help child into related information, and creates a quick fix from the child's primary span suggestion.

## Dependencies
This fixture depends on `diagnostic_severity`, lint tag assignment in `map_rust_diagnostic_to_lsp`, `map_rust_child_diagnostic`, `Applicability::MachineApplicable`, and code-action serialization/debug output.

## Integration points
The file validates the common editor experience for compiler lint diagnostics: warning squiggles, faded unused symbols through diagnostic tags, related help diagnostics, and an available quick fix.

## Risks
Changes to warning remapping defaults, rustc lint message text, tag assignment, or quick-fix applicability filtering can change the expected output. Incorrect edit ranges would produce a fix that renames the wrong text.

## Test/build signals
The `rustc_unused_variable` unit test passing confirms the default unused-variable warning path still emits the expected severity, tag, related information, and `_foo` quick fix.
