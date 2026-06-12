# Research: sources/rust-clippy/clippy_lints/src/methods/manual_next_back.rs

## Purpose
`manual_next_back.rs` detects `rev().next()` and suggests `next_back`. The file is part of Clippy's `methods` lint area and reports through `MANUAL_NEXT_BACK`.

## Important APIs/Data Structures
Entry points: `check`. Diagnostics are emitted with `span_lint_and_sugg`. Suggestion applicability values used here include `MachineApplicable`.

## Control Flow
The control path starts from `check`, then layers guards for trait implementation checks, and type-checking results. After the HIR and type predicates match, the file constructs snippets or multipart edits and emits the relevant lint. Recognizable control-flow behaviors in this source include: emits a direct replacement suggestion when spans and snippets are reliable, marks mechanically safe rewrites where the source pattern is fully recognized, and confirms the relevant standard trait relationship instead of relying on method names alone.

## Dependencies
Top-level dependencies come from `clippy_utils`, `rustc_errors`, `rustc_hir`, `rustc_lint`. The file relies on diagnostic symbols such as `DoubleEndedIterator`, `Iterator`. These imports connect the lint to rustc HIR/type data, Clippy helper utilities, and standard-library diagnostic item names.

## Integration Points
The methods dispatcher calls this checker when it has already recognized the surrounding method-chain shape for `manual_next_back`. It reports through `MANUAL_NEXT_BACK`, so lint registration, levels, documentation, and UI tests are managed by the parent methods lint module. Type integration is centered on `DoubleEndedIterator`, `Iterator`, preventing lookalike user methods from triggering most rewrites.

## Risks
The main risk is false positives from matching only method names; this file mitigates that with type, trait, or diagnostic-item checks before emitting.

## Test/Build Signals
UI tests should exercise both matching and nonmatching method chains, including custom methods with the same names where type guards should suppress the lint. Suggestion tests should verify spans, snippets, and applicability markings, especially around comments and macro expansions. Build signals are successful resolution of `clippy_utils`, `rustc_errors`, `rustc_hir`, `rustc_lint` and continued availability of the diagnostic symbols `DoubleEndedIterator`, `Iterator`.
