# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/diagnostics/test_data/rustc_unused_variable_as_info.txt

## Purpose
This fixture records the `unused_variables` warning when diagnostics configuration remaps it to LSP `Information`. It ensures severity remapping is independent of tags, related information, and fixes.

## Important APIs/data structures
The primary diagnostic uses severity `Information`, rustc code `unused_variables`, `Unnecessary` tag, related help information, and a hint diagnostic with a `_foo` quick fix.

## Control flow
The associated test sets `DiagnosticsMapConfig::warnings_as_info` to include `unused_variables`. `diagnostic_severity` maps the rustc warning to LSP information, then `map_rust_diagnostic_to_lsp` continues with normal unused-variable processing.

## Dependencies
The fixture depends on `DiagnosticsMapConfig::warnings_as_info`, lint matching helpers, `map_rust_child_diagnostic`, and the code-action mapping for machine-applicable suggestions.

## Integration points
This file covers the user setting that downgrades selected warnings to informational diagnostics while keeping editor affordances for unused code and quick fixes.

## Risks
Severity configuration precedence matters because `warnings_as_hint` is checked before `warnings_as_info`. Changes to that order or lint group matching can change this output.

## Test/build signals
The `rustc_unused_variable_as_info` unit test passing confirms warning-to-information remapping works for rustc lints.
