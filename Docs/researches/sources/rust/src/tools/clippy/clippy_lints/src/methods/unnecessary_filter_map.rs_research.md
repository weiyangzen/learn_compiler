# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/unnecessary_filter_map.rs

## Purpose
Detects `filter_map`/`find_map` closures that only map or only filter.

## Important APIs/Data Structures
functions `check`, `check_expression`; enums `Kind`. Primary lint constants or diagnostic targets observed in the file: `UNNECESSARY_FILTER_MAP, UNNECESSARY_FIND_MAP`.

## Control Flow
The methods pass supplies a prefiltered HIR shape to the local entry point. The checker then narrows by resolved type or diagnostic item, inspects local expression structure with the helpers above, and emits `UNNECESSARY_FILTER_MAP, UNNECESSARY_FIND_MAP` through span_lint. Control is intentionally early-return based so unrelated methods or uncertain shapes stay silent.

## Dependencies
Imports are rooted in super, clippy_utils, core, rustc_hir as hir, rustc_hir, rustc_lint, rustc_span, std. The file relies on rustc HIR/typeck data for method resolution and on `clippy_utils` for diagnostics, snippets, symbols, and reusable semantic predicates.

## Integration Points
This file is a leaf checker under `clippy_lints::methods`; it is invoked by the central methods dispatcher only after the surrounding method name/chain has been recognized. Its observable integration contract is emitting `UNNECESSARY_FILTER_MAP, UNNECESSARY_FIND_MAP` without mutating shared lint configuration or progress state.

## Risks
Main risks are false positives from over-broad pattern matching and invalid suggestions when evaluation order, ownership, type inference, or macro hygiene matters. Local safeguards visible in the source include HIR visitor traversal.

## Test/Build Signals
Expected validation is Clippy UI coverage for `UNNECESSARY_FILTER_MAP, UNNECESSARY_FIND_MAP`, including positive examples, negative lookalikes, macro/span cases, and suggestion stderr stability. Build signals are successful compilation of this lint module against rustc private APIs plus compiletest output for applicability and multipart suggestions.
