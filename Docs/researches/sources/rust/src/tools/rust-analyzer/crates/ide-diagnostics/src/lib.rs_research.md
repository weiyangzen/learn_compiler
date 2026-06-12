# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/lib.rs

## Purpose
This file is the public and orchestration layer for rust-analyzer IDE diagnostics. It converts syntax parse errors, ad hoc IDE-only checks, and structured `hir::diagnostics::AnyDiagnostic` values into serializable `Diagnostic` records with ranges, severities, diagnostic codes, optional quick fixes, and lint metadata.

## Important APIs/data structures
`DiagnosticCode` classifies rustc hard errors, syntax errors, rustc lints, Clippy lints, and rust-analyzer diagnostics, and provides stable strings plus documentation URLs. `Diagnostic` stores code, message, `FileRange`, severity, unused/experimental flags, optional `Assist` fixes, and an optional `main_node` used for lint attributes. `DiagnosticsConfig` controls enablement, disabled codes, style lints, snippet support, import insertion preferences, rename conflict display, and term-search settings. `DiagnosticsContext` carries config, `Semantics`, resolve strategy, edition, display target, and nightly-channel state into individual handler modules.

## Control flow
`syntax_diagnostics` attaches an edition to the file, skips if `syntax-error` is disabled, and emits up to 128 parser errors. `semantic_diagnostics` first scans all descendants for ad hoc diagnostics (`useless_braces`, `field_shorthand`, `json_is_not_rust`), resolves the containing module/crate, obtains HIR diagnostics when parse errors are not excessive, and dispatches every `AnyDiagnostic` variant to a corresponding handler. It then filters disabled and experimental diagnostics, applies lint severity calculation from defaults and `#[allow]/#[warn]/#[deny]/#[forbid]`, removes `Allow` diagnostics, and suppresses or strips fixes for diagnostics originating from external/proc macro expansions. `full_diagnostics` simply concatenates syntax and semantic output.

## Dependencies
The file depends heavily on `hir` for semantic diagnostics, macro span maps, crate/display-target data, lint attrs, and syntax-to-HIR mapping. It uses `ide_db` for root database access, severities, generated lint tables, assists/fixes, source changes, labels, rename/import configs, and file ranges. It uses `syntax` AST nodes, pointers, editions, and text ranges. The handler modules listed at the top are the integration surface for diagnostic-specific rendering and fixes.

## Integration points
Editor-facing diagnostic requests enter through `syntax_diagnostics`, `semantic_diagnostics`, or `full_diagnostics`. Handler modules call local helpers such as `Diagnostic::new_with_syntax_node_ptr`, `fix`, `unresolved_fix`, and `adjusted_display_range`. Lint processing integrates generated rustc and Clippy lint metadata with HIR lint-attribute lookup. Macro handling integrates with expansion span maps to avoid reporting unsuitable diagnostics from dependency or proc-macro-generated code.

## Risks
The central `AnyDiagnostic` match must stay synchronized with HIR diagnostic variants and handler modules. Lint severity logic is sensitive to edition, module outline boundaries, and macro parent files, so regressions may misreport warnings as errors or hide diagnostics. The full descendant scan for ad hoc diagnostics is explicitly expensive. Macro-origin filtering is conservative and can either suppress useful diagnostics or leak fixes that would edit generated/dependency code if span handling changes.

## Test/build signals
The companion `tests.rs` file provides fixture-driven diagnostics and fix validation. Handler modules also contain focused tests. Build coverage comes from the `ide-diagnostics` crate compiling against `hir`, generated lint tables, and every handler referenced in the large dispatch. The most relevant test signals are fixture annotation comparisons, disabled-diagnostic checks, minicore smoke coverage, and the real-world tracing regression fixture.
