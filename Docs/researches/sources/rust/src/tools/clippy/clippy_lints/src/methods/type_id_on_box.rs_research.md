# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/type_id_on_box.rs

## Purpose
Warns that `.type_id()` on `Box<dyn Trait>` returns the box type id, not the boxed value type id.

## Important APIs/Data Structures
functions `is_subtrait_of_any`, `check`. Primary lint constants or diagnostic targets observed in the file: `TYPE_ID_ON_BOX`.

## Control Flow
The methods pass supplies a prefiltered HIR shape to the local entry point. The checker then narrows by resolved type or diagnostic item, inspects local expression structure with the helpers above, and emits `TYPE_ID_ON_BOX` through span_lint_and_then. Control is intentionally early-return based so unrelated methods or uncertain shapes stay silent.

## Dependencies
Imports are rooted in crate, clippy_utils, rustc_errors, rustc_hir, rustc_lint, rustc_middle, rustc_span. The file relies on rustc HIR/typeck data for method resolution and on `clippy_utils` for diagnostics, snippets, symbols, and reusable semantic predicates.

## Integration Points
This file is a leaf checker under `clippy_lints::methods`; it is invoked by the central methods dispatcher only after the surrounding method name/chain has been recognized. Its observable integration contract is emitting `TYPE_ID_ON_BOX` without mutating shared lint configuration or progress state.

## Risks
Main risks are false positives from over-broad pattern matching and invalid suggestions when evaluation order, ownership, type inference, or macro hygiene matters. Local safeguards visible in the source include MaybeIncorrect suggestions.

## Test/Build Signals
Expected validation is Clippy UI coverage for `TYPE_ID_ON_BOX`, including positive examples, negative lookalikes, macro/span cases, and suggestion stderr stability. Build signals are successful compilation of this lint module against rustc private APIs plus compiletest output for applicability and multipart suggestions.
