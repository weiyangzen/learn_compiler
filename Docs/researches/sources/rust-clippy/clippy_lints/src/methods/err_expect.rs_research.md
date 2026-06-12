# Research: sources/rust-clippy/clippy_lints/src/methods/err_expect.rs

## Purpose
`err_expect.rs` detects `.err().expect()` on `Result` and suggests `expect_err` when available. The file is part of Clippy's `methods` lint area and reports through `ERR_EXPECT`.

## Important APIs/Data Structures
Entry points: `check`. Notable helpers: `get_data_type`. Diagnostics are emitted with `span_lint_and_sugg`. Suggestion applicability values used here include `MachineApplicable`.

## Control Flow
The control path starts from `check`, then layers guards for MSRV gates, and type-checking results. After the HIR and type predicates match, the file constructs snippets or multipart edits and emits the relevant lint. Recognizable control-flow behaviors in this source include: gates suggestions on the configured minimum supported Rust version, emits a direct replacement suggestion when spans and snippets are reliable, and marks mechanically safe rewrites where the source pattern is fully recognized.

## Dependencies
Top-level dependencies come from `super`, `clippy_utils`, `rustc_errors`, `rustc_lint`, `rustc_middle`, `rustc_span`. The file relies on diagnostic symbols such as `Result`. These imports connect the lint to rustc HIR/type data, Clippy helper utilities, and standard-library diagnostic item names.

## Integration Points
The methods dispatcher calls this checker when it has already recognized the surrounding method-chain shape for `err_expect`. It reports through `ERR_EXPECT`, so lint registration, levels, documentation, and UI tests are managed by the parent methods lint module. Type integration is centered on `Result`, preventing lookalike user methods from triggering most rewrites. MSRV integration prevents suggestions for APIs unavailable to the configured Rust version.

## Risks
The main risk is false positives from matching only method names; this file mitigates that with type, trait, or diagnostic-item checks before emitting.

## Test/Build Signals
UI tests should exercise both matching and nonmatching method chains, including custom methods with the same names where type guards should suppress the lint. MSRV tests should cover the threshold where the suggested API becomes available. Suggestion tests should verify spans, snippets, and applicability markings, especially around comments and macro expansions. Build signals are successful resolution of `super`, `clippy_utils`, `rustc_errors`, `rustc_lint`, `rustc_middle`, `rustc_span` and continued availability of the diagnostic symbols `Result`.
