# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/utils.rs

## Purpose
Provides shared helper analysis for method lints, especially deref-to-slice and clone/copy necessity checks.

## Important APIs/Data Structures
functions `derefs_to_slice`, `clone_or_copy_needed`, `pat_bindings`, `get_last_chain_binding_hir_id`; structs `CloneOrCopyVisitor`. Primary lint constants or diagnostic targets observed in the file: `no local lint constant; helper-only file`.

## Control Flow
The methods pass supplies a prefiltered HIR shape to the local entry point. The checker then narrows by resolved type or diagnostic item, inspects local expression structure with the helpers above, and emits `no local lint constant; helper-only file` through diagnostics emitted by callers or helper consumers. Control is intentionally early-return based so unrelated methods or uncertain shapes stay silent.

## Dependencies
Imports are rooted in clippy_utils, rustc_hir, rustc_lint, rustc_middle, rustc_span. The file relies on rustc HIR/typeck data for method resolution and on `clippy_utils` for diagnostics, snippets, symbols, and reusable semantic predicates.

## Integration Points
This file is a leaf checker under `clippy_lints::methods`; it is invoked by the central methods dispatcher only after the surrounding method name/chain has been recognized. Its observable integration contract is emitting `no local lint constant; helper-only file` without mutating shared lint configuration or progress state.

## Risks
Main risks are false positives from over-broad pattern matching and invalid suggestions when evaluation order, ownership, type inference, or macro hygiene matters. Local safeguards visible in the source include macro-span filtering, HIR visitor traversal.

## Test/Build Signals
Expected validation is Clippy UI coverage for `no local lint constant; helper-only file`, including positive examples, negative lookalikes, macro/span cases, and suggestion stderr stability. Build signals are successful compilation of this lint module against rustc private APIs plus compiletest output for applicability and multipart suggestions.
