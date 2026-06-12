# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/swap_with_temporary.rs

## Purpose
Detects `mem::swap` involving mutable references to temporary values.

## Important APIs/Data Structures
functions `check`, `emit_note`, `emit_lint_useless`, `emit_lint_assign`; enums `ArgKind`; constants `MSG_TEMPORARY`, `MSG_TEMPORARY_REFMUT`. Primary lint constants or diagnostic targets observed in the file: `SWAP_WITH_TEMPORARY`.

## Control Flow
The methods pass supplies a prefiltered HIR shape to the local entry point. The checker then narrows by resolved type or diagnostic item, inspects local expression structure with the helpers above, and emits `SWAP_WITH_TEMPORARY` through span_lint_and_then. Control is intentionally early-return based so unrelated methods or uncertain shapes stay silent.

## Dependencies
Imports are rooted in clippy_utils, rustc_ast, rustc_errors, rustc_hir, rustc_lint, rustc_middle, rustc_span, super. The file relies on rustc HIR/typeck data for method resolution and on `clippy_utils` for diagnostics, snippets, symbols, and reusable semantic predicates.

## Integration Points
This file is a leaf checker under `clippy_lints::methods`; it is invoked by the central methods dispatcher only after the surrounding method name/chain has been recognized. Its observable integration contract is emitting `SWAP_WITH_TEMPORARY` without mutating shared lint configuration or progress state.

## Risks
Main risks are false positives from over-broad pattern matching and invalid suggestions when evaluation order, ownership, type inference, or macro hygiene matters. Local safeguards visible in the source include machine-applicable suggestions, macro-span filtering.

## Test/Build Signals
Expected validation is Clippy UI coverage for `SWAP_WITH_TEMPORARY`, including positive examples, negative lookalikes, macro/span cases, and suggestion stderr stability. Build signals are successful compilation of this lint module against rustc private APIs plus compiletest output for applicability and multipart suggestions.
