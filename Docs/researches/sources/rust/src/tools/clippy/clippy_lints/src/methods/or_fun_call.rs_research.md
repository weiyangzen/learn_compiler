# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/or_fun_call.rs

## Purpose
Finds eager fallback construction in `or`, `unwrap_or`, `map_or`, and entry APIs, and also detects default construction that can use default-specific methods.

## Important APIs/Data Structures
functions `check`, `check_unwrap_or_default`, `check_or_fn_call`, `closure_body_returns_empty_to_string`. Primary lint constants or diagnostic targets observed in the file: `KNOW_TYPES, MSRV, OR_FUN_CALL, RESULT_UNWRAP_OR_DEFAULT, UNWRAP_OR_DEFAULT`.

## Control Flow
The methods pass supplies a prefiltered HIR shape to the local entry point. The checker then narrows by resolved type or diagnostic item, inspects local expression structure with the helpers above, and emits `KNOW_TYPES, MSRV, OR_FUN_CALL, RESULT_UNWRAP_OR_DEFAULT, UNWRAP_OR_DEFAULT` through span_lint_and_sugg. Control is intentionally early-return based so unrelated methods or uncertain shapes stay silent.

## Dependencies
Imports are rooted in std, clippy_utils, rustc_ast as ast, rustc_errors, rustc_hir as hir, rustc_lint, rustc_middle, rustc_span, super. The file relies on rustc HIR/typeck data for method resolution and on `clippy_utils` for diagnostics, snippets, symbols, and reusable semantic predicates.

## Integration Points
This file is a leaf checker under `clippy_lints::methods`; it is invoked by the central methods dispatcher only after the surrounding method name/chain has been recognized. Its observable integration contract is emitting `KNOW_TYPES, MSRV, OR_FUN_CALL, RESULT_UNWRAP_OR_DEFAULT, UNWRAP_OR_DEFAULT` without mutating shared lint configuration or progress state.

## Risks
Main risks are false positives from over-broad pattern matching and invalid suggestions when evaluation order, ownership, type inference, or macro hygiene matters. Local safeguards visible in the source include MSRV gates, machine-applicable suggestions, constant evaluation, HIR visitor traversal.

## Test/Build Signals
Expected validation is Clippy UI coverage for `KNOW_TYPES, MSRV, OR_FUN_CALL, RESULT_UNWRAP_OR_DEFAULT, UNWRAP_OR_DEFAULT`, including positive examples, negative lookalikes, macro/span cases, and suggestion stderr stability. Build signals are successful compilation of this lint module against rustc private APIs plus compiletest output for applicability and multipart suggestions.
