# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/some_filter.rs

## Purpose
Rewrites `Some(value).filter(|_| condition)` to `condition.then_some(value)` under the appropriate MSRV.

## Important APIs/Data Structures
functions `check`. Primary lint constants or diagnostic targets observed in the file: `BOOL_THEN_SOME, SOME_FILTER`.

## Control Flow
The methods pass supplies a prefiltered HIR shape to the local entry point. The checker then narrows by resolved type or diagnostic item, inspects local expression structure with the helpers above, and emits `BOOL_THEN_SOME, SOME_FILTER` through span_lint_and_then. Control is intentionally early-return based so unrelated methods or uncertain shapes stay silent.

## Dependencies
Imports are rooted in clippy_utils, rustc_ast, rustc_errors, rustc_hir, rustc_lint, super. The file relies on rustc HIR/typeck data for method resolution and on `clippy_utils` for diagnostics, snippets, symbols, and reusable semantic predicates.

## Integration Points
This file is a leaf checker under `clippy_lints::methods`; it is invoked by the central methods dispatcher only after the surrounding method name/chain has been recognized. Its observable integration contract is emitting `BOOL_THEN_SOME, SOME_FILTER` without mutating shared lint configuration or progress state.

## Risks
Main risks are false positives from over-broad pattern matching and invalid suggestions when evaluation order, ownership, type inference, or macro hygiene matters. Local safeguards visible in the source include MSRV gates, MaybeIncorrect suggestions, constant evaluation.

## Test/Build Signals
Expected validation is Clippy UI coverage for `BOOL_THEN_SOME, SOME_FILTER`, including positive examples, negative lookalikes, macro/span cases, and suggestion stderr stability. Build signals are successful compilation of this lint module against rustc private APIs plus compiletest output for applicability and multipart suggestions.
