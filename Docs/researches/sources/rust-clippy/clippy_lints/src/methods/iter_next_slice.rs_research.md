# Research: sources/rust-clippy/clippy_lints/src/methods/iter_next_slice.rs

## Purpose
`iter_next_slice.rs` detects `.iter().next()` on slices, arrays, and vectors and suggests direct element access. The file is part of Clippy's `methods` lint area and reports through `ITER_NEXT_SLICE`.

## Important APIs/Data Structures
Entry points: `check`. Notable helpers: `is_vec_or_array`. Diagnostics are emitted with `span_lint_and_sugg`. Suggestion applicability values used here include `MachineApplicable`.

## Control Flow
The control path starts from `check`, then layers guards for type-checking results, parent-expression inspection, and higher-level range parsing. After the HIR and type predicates match, the file constructs snippets or multipart edits and emits the relevant lint. Recognizable control-flow behaviors in this source include: emits a direct replacement suggestion when spans and snippets are reliable, and marks mechanically safe rewrites where the source pattern is fully recognized.

## Dependencies
Top-level dependencies come from `super`, `clippy_utils`, `rustc_ast`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `rustc_middle`, `rustc_span`. The file relies on diagnostic symbols such as `Vec`. These imports connect the lint to rustc HIR/type data, Clippy helper utilities, and standard-library diagnostic item names.

## Integration Points
The methods dispatcher calls this checker when it has already recognized the surrounding method-chain shape for `iter_next_slice`. It reports through `ITER_NEXT_SLICE`, so lint registration, levels, documentation, and UI tests are managed by the parent methods lint module. Type integration is centered on `Vec`, preventing lookalike user methods from triggering most rewrites.

## Risks
The main risk is false positives from matching only method names; this file mitigates that with type, trait, or diagnostic-item checks before emitting.

## Test/Build Signals
UI tests should exercise both matching and nonmatching method chains, including custom methods with the same names where type guards should suppress the lint. Suggestion tests should verify spans, snippets, and applicability markings, especially around comments and macro expansions. Build signals are successful resolution of `super`, `clippy_utils`, `rustc_ast`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `rustc_middle`, `rustc_span` and continued availability of the diagnostic symbols `Vec`.
