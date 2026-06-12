# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/wrong_self_convention.rs

## Purpose
Checks receiver kinds against Rust method naming conventions such as `as_`, `to_`, and `into_`.

## Important APIs/Data Structures
functions `check`; enums `Convention`; constants `CONVENTIONS`. Primary lint constants or diagnostic targets observed in the file: `CONVENTIONS, WRONG_SELF_CONVENTION`.

## Control Flow
The methods pass supplies a prefiltered HIR shape to the local entry point. The checker then narrows by resolved type or diagnostic item, inspects local expression structure with the helpers above, and emits `CONVENTIONS, WRONG_SELF_CONVENTION` through span_lint_and_help. Control is intentionally early-return based so unrelated methods or uncertain shapes stay silent.

## Dependencies
Imports are rooted in clippy_utils, itertools, rustc_lint, rustc_middle, rustc_span, std, super. The file relies on rustc HIR/typeck data for method resolution and on `clippy_utils` for diagnostics, snippets, symbols, and reusable semantic predicates.

## Integration Points
This file is a leaf checker under `clippy_lints::methods`; it is invoked by the central methods dispatcher only after the surrounding method name/chain has been recognized. Its observable integration contract is emitting `CONVENTIONS, WRONG_SELF_CONVENTION` without mutating shared lint configuration or progress state.

## Risks
Main risks are false positives from over-broad pattern matching and invalid suggestions when evaluation order, ownership, type inference, or macro hygiene matters. Local safeguards visible in the source include type/HIR shape checks and source span quality.

## Test/Build Signals
Expected validation is Clippy UI coverage for `CONVENTIONS, WRONG_SELF_CONVENTION`, including positive examples, negative lookalikes, macro/span cases, and suggestion stderr stability. Build signals are successful compilation of this lint module against rustc private APIs plus compiletest output for applicability and multipart suggestions.
