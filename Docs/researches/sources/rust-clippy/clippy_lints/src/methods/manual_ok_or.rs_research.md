# Research: sources/rust-clippy/clippy_lints/src/methods/manual_ok_or.rs

## Purpose
`manual_ok_or.rs` detects manual `Option::ok_or` patterns built from `map(Ok).unwrap_or(Err(...))`. The file is part of Clippy's `methods` lint area and reports through `MANUAL_OK_OR`.

## Important APIs/Data Structures
Entry points: `check`. Notable helpers: `is_ok_wrapping`. Diagnostics are emitted with `span_lint_and_sugg`. Suggestion applicability values used here include `MachineApplicable`.

## Control Flow
The control path starts from `check`, then layers guards for closure-body inspection, path and associated-item resolution, and type-checking results. After the HIR and type predicates match, the file constructs snippets or multipart edits and emits the relevant lint. Recognizable control-flow behaviors in this source include: emits a direct replacement suggestion when spans and snippets are reliable, marks mechanically safe rewrites where the source pattern is fully recognized, and opens closure bodies and compares parameters, returned expressions, or captures.

## Dependencies
Top-level dependencies come from `clippy_utils`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `rustc_span`, `super`. The file relies on diagnostic symbols such as `Option`. These imports connect the lint to rustc HIR/type data, Clippy helper utilities, and standard-library diagnostic item names.

## Integration Points
The methods dispatcher calls this checker when it has already recognized the surrounding method-chain shape for `manual_ok_or`. It reports through `MANUAL_OK_OR`, so lint registration, levels, documentation, and UI tests are managed by the parent methods lint module. Type integration is centered on `Option`, preventing lookalike user methods from triggering most rewrites.

## Risks
The main risk is false positives from matching only method names; this file mitigates that with type, trait, or diagnostic-item checks before emitting.

## Test/Build Signals
UI tests should exercise both matching and nonmatching method chains, including custom methods with the same names where type guards should suppress the lint. Closure-shape tests should include simple closures, block bodies, captures, and parameter patterns that almost match but should be rejected. Suggestion tests should verify spans, snippets, and applicability markings, especially around comments and macro expansions. Build signals are successful resolution of `clippy_utils`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `rustc_span`, `super` and continued availability of the diagnostic symbols `Option`.
