# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/unnecessary_sort_by.rs

## Purpose
Detects sort comparator closures that can use `sort`, `sort_by_key`, or unstable equivalents.

## Important APIs/Data Structures
functions `mirrored_exprs`, `mapping_of_mirrored_pats`, `detect_lint`, `expr_borrows`, `expr_is_field_access`, `check`; structs `SortByKeyDetection`, `BindingKey`, `BindingValue`; enums `LintTrigger`, `BindingSource`. Primary lint constants or diagnostic targets observed in the file: `UNNECESSARY_SORT_BY`.

## Control Flow
The methods pass supplies a prefiltered HIR shape to the local entry point. The checker then narrows by resolved type or diagnostic item, inspects local expression structure with the helpers above, and emits `UNNECESSARY_SORT_BY` through span_lint_and_then. Control is intentionally early-return based so unrelated methods or uncertain shapes stay silent.

## Dependencies
Imports are rooted in clippy_utils, rustc_data_structures, rustc_errors, rustc_hir, rustc_lint, rustc_middle, rustc_span, std, super. The file relies on rustc HIR/typeck data for method resolution and on `clippy_utils` for diagnostics, snippets, symbols, and reusable semantic predicates.

## Integration Points
This file is a leaf checker under `clippy_lints::methods`; it is invoked by the central methods dispatcher only after the surrounding method name/chain has been recognized. Its observable integration contract is emitting `UNNECESSARY_SORT_BY` without mutating shared lint configuration or progress state.

## Risks
Main risks are false positives from over-broad pattern matching and invalid suggestions when evaluation order, ownership, type inference, or macro hygiene matters. Local safeguards visible in the source include MaybeIncorrect suggestions, machine-applicable suggestions.

## Test/Build Signals
Expected validation is Clippy UI coverage for `UNNECESSARY_SORT_BY`, including positive examples, negative lookalikes, macro/span cases, and suggestion stderr stability. Build signals are successful compilation of this lint module against rustc private APIs plus compiletest output for applicability and multipart suggestions.
