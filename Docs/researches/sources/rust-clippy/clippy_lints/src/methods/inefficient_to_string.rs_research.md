# Research: sources/rust-clippy/clippy_lints/src/methods/inefficient_to_string.rs

## Purpose
`inefficient_to_string.rs` detects pre-specialization `to_string` calls on references where explicit deref is faster. The file is part of Clippy's `methods` lint area and reports through `INEFFICIENT_TO_STRING`.

## Important APIs/Data Structures
Entry points: `check`. Notable helpers: `specializes_tostring`. Diagnostics are emitted with `span_lint_and_then`. Suggestion applicability values used here include `MachineApplicable`.

## Control Flow
The control path starts from `check`, then layers guards for MSRV gates, and type-checking results. After the HIR and type predicates match, the file constructs snippets or multipart edits and emits the relevant lint. Recognizable control-flow behaviors in this source include: gates suggestions on the configured minimum supported Rust version, builds richer diagnostics with notes, help, or multipart suggestions, and marks mechanically safe rewrites where the source pattern is fully recognized.

## Dependencies
Top-level dependencies come from `clippy_utils`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `rustc_middle`, `super`. The file relies on diagnostic symbols such as `Cow`, `to_string_method`. These imports connect the lint to rustc HIR/type data, Clippy helper utilities, and standard-library diagnostic item names.

## Integration Points
The methods dispatcher calls this checker when it has already recognized the surrounding method-chain shape for `inefficient_to_string`. It reports through `INEFFICIENT_TO_STRING`, so lint registration, levels, documentation, and UI tests are managed by the parent methods lint module. MSRV integration prevents suggestions for APIs unavailable to the configured Rust version.

## Risks
The main risk is false positives from matching only method names; this file mitigates that with type, trait, or diagnostic-item checks before emitting.

## Test/Build Signals
UI tests should exercise both matching and nonmatching method chains, including custom methods with the same names where type guards should suppress the lint. MSRV tests should cover the threshold where the suggested API becomes available. Suggestion tests should verify spans, snippets, and applicability markings, especially around comments and macro expansions. Build signals are successful resolution of `clippy_utils`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `rustc_middle`, `super` and continued availability of the diagnostic symbols `Cow`, `to_string_method`.
