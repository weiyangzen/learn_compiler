# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/unnecessary_iter_cloned.rs

## Purpose
Detects unnecessary `cloned`/`copied` iteration before loops or `IntoIterator` use.

## Important APIs/Data Structures
functions `check`, `check_for_loop_iter`, `is_into_iter`. Primary lint constants or diagnostic targets observed in the file: `MUT, UNNECESSARY_TO_OWNED`.

## Control Flow
The methods pass supplies a prefiltered HIR shape to the local entry point. The checker then narrows by resolved type or diagnostic item, inspects local expression structure with the helpers above, and emits `MUT, UNNECESSARY_TO_OWNED` through span_lint_and_then. Control is intentionally early-return based so unrelated methods or uncertain shapes stay silent.

## Dependencies
Imports are rooted in super, clippy_utils, core, itertools, rustc_errors, rustc_hir, rustc_lint, rustc_span. The file relies on rustc HIR/typeck data for method resolution and on `clippy_utils` for diagnostics, snippets, symbols, and reusable semantic predicates.

## Integration Points
This file is a leaf checker under `clippy_lints::methods`; it is invoked by the central methods dispatcher only after the surrounding method name/chain has been recognized. Its observable integration contract is emitting `MUT, UNNECESSARY_TO_OWNED` without mutating shared lint configuration or progress state.

## Risks
Main risks are false positives from over-broad pattern matching and invalid suggestions when evaluation order, ownership, type inference, or macro hygiene matters. Local safeguards visible in the source include MaybeIncorrect suggestions, machine-applicable suggestions, HIR visitor traversal.

## Test/Build Signals
Expected validation is Clippy UI coverage for `MUT, UNNECESSARY_TO_OWNED`, including positive examples, negative lookalikes, macro/span cases, and suggestion stderr stability. Build signals are successful compilation of this lint module against rustc private APIs plus compiletest output for applicability and multipart suggestions.
