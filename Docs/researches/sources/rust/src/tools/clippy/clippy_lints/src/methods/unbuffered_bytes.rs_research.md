# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/unbuffered_bytes.rs

## Purpose
Warns about byte-by-byte iteration on unbuffered `Read` values.

## Important APIs/Data Structures
functions `check`. Primary lint constants or diagnostic targets observed in the file: `UNBUFFERED_BYTES`.

## Control Flow
The methods pass supplies a prefiltered HIR shape to the local entry point. The checker then narrows by resolved type or diagnostic item, inspects local expression structure with the helpers above, and emits `UNBUFFERED_BYTES` through span_lint_and_help. Control is intentionally early-return based so unrelated methods or uncertain shapes stay silent.

## Dependencies
Imports are rooted in super, clippy_utils, rustc_hir as hir, rustc_lint. The file relies on rustc HIR/typeck data for method resolution and on `clippy_utils` for diagnostics, snippets, symbols, and reusable semantic predicates.

## Integration Points
This file is a leaf checker under `clippy_lints::methods`; it is invoked by the central methods dispatcher only after the surrounding method name/chain has been recognized. Its observable integration contract is emitting `UNBUFFERED_BYTES` without mutating shared lint configuration or progress state.

## Risks
Main risks are false positives from over-broad pattern matching and invalid suggestions when evaluation order, ownership, type inference, or macro hygiene matters. Local safeguards visible in the source include type/HIR shape checks and source span quality.

## Test/Build Signals
Expected validation is Clippy UI coverage for `UNBUFFERED_BYTES`, including positive examples, negative lookalikes, macro/span cases, and suggestion stderr stability. Build signals are successful compilation of this lint module against rustc private APIs plus compiletest output for applicability and multipart suggestions.
