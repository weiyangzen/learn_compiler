# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/diagnostics/flycheck_to_proto.rs

## Purpose
This module converts rustc, Cargo, and Clippy JSON diagnostics received through flycheck into LSP diagnostics and optional code actions. It is the bridge between `crate::flycheck::Diagnostic` structures and the editor-facing `lsp_types::Diagnostic` output used by rust-analyzer.

## Important APIs/data structures
The main API is `map_rust_diagnostic_to_lsp`, which accepts `DiagnosticsMapConfig`, a flycheck `Diagnostic`, a workspace root, and a `GlobalStateSnapshot`, returning a vector of `MappedRustDiagnostic`. `MappedRustDiagnostic` carries the target URL, the LSP diagnostic, and an optional boxed `Fix`. Internal helpers include `diagnostic_severity`, `position`, `location`, `primary_location`, `diagnostic_related_information`, `resolve_path`, `map_rust_child_diagnostic`, `rustc_code_description`, and `clippy_code_description`. `SubDiagnostic` stores related information plus a suggested fix, while `MappedRustChildDiagnostic` distinguishes labelled child diagnostics from spanless message lines.

## Control flow
The mapper partitions rustc spans into primary and secondary spans. Diagnostics without primary spans are dropped, ignored codes from `check_ignore` are filtered, severity is mapped with warning overrides, and scoped lint codes like `clippy::lint_name` are split into `source` and `code`. Secondary spans and child diagnostics become `related_information`, hint diagnostics, or quick fixes. For macro expansions, the mapper walks the expansion stack, prefers primary locations inside the workspace, emits hint diagnostics at macro call sites, and back-references the exact error location. Finally, each primary span creates a primary LSP diagnostic, and each related child can create an additional hint diagnostic with an optional code action.

## Dependencies
The module depends on `crate::flycheck` diagnostic types, `DiagnosticsMapConfig`, `Fix`, `GlobalStateSnapshot`, position encoding from `line_index`, `lsp_ext::CodeAction`, `lsp::to_proto::url_from_abs_path`, `lsp_types`, `vfs::AbsPath`, `smallvec`, `itertools`, and `rustc_hash::FxHashMap`. Tests use `GlobalState`, `Config`, `expect_test`, `serde_json`, and fixture files under `diagnostics/test_data`.

## Integration points
Flycheck produces the `Diagnostic` values consumed here, and the diagnostics collection stores the resulting LSP diagnostics and `CheckFixes`. `GlobalStateSnapshot` supplies negotiated position encoding, so UTF-8 and UTF-16 clients receive correct ranges. `DiagnosticsMapConfig` connects user configuration for warning remapping, prefix remapping, and ignored check codes. The generated code actions use rust-analyzer's snippet workspace edit extension.

## Risks
Range conversion is sensitive to rustc's one-based lines, one-based columns, Unicode text, empty text arrays, and saturating arithmetic. Macro expansion handling can misplace diagnostics if dummy macro files or workspace-relative path resolution are wrong. Quick fixes rely on rustc applicability and can be unsafe if incomplete suggestions are accepted. Source/code splitting assumes only one `::` separator for scoped lints. Prefix remapping may generate incorrect paths if mappings overlap or omit separators.

## Test/build signals
The in-module tests deserialize representative rustc and Clippy JSON diagnostics and compare `MappedRustDiagnostic` debug output against `test_data/*.txt` expect files. Covered cases include severity remapping, Clippy source/code descriptions, UTF range mapping, macro origin diagnostics, multi-line fixes, empty-file line handling, unused-variable tags and fixes, and rustc error URLs. The tests are gated out on Windows because the expected paths are Unix-style.
