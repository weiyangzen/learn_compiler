# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/should_implement_trait.rs

## Purpose
Warns about exported inherent methods that look like standard trait methods but do not implement those traits.

## Important APIs/Data Structures
functions `check_impl_item`; structs `ShouldImplTraitCase`; enums `OutType`; constants `TRAIT_METHODS`. Primary lint constants or diagnostic targets observed in the file: `SHOULD_IMPLEMENT_TRAIT, TRAIT_METHODS`.

## Control Flow
The methods pass supplies a prefiltered HIR shape to the local entry point. The checker then narrows by resolved type or diagnostic item, inspects local expression structure with the helpers above, and emits `SHOULD_IMPLEMENT_TRAIT, TRAIT_METHODS` through span_lint_and_help. Control is intentionally early-return based so unrelated methods or uncertain shapes stay silent.

## Dependencies
Imports are rooted in clippy_utils, rustc_abi, rustc_hir, rustc_lint, rustc_middle, rustc_span, super. The file relies on rustc HIR/typeck data for method resolution and on `clippy_utils` for diagnostics, snippets, symbols, and reusable semantic predicates.

## Integration Points
This file is a leaf checker under `clippy_lints::methods`; it is invoked by the central methods dispatcher only after the surrounding method name/chain has been recognized. Its observable integration contract is emitting `SHOULD_IMPLEMENT_TRAIT, TRAIT_METHODS` without mutating shared lint configuration or progress state.

## Risks
Main risks are false positives from over-broad pattern matching and invalid suggestions when evaluation order, ownership, type inference, or macro hygiene matters. Local safeguards visible in the source include type/HIR shape checks and source span quality.

## Test/Build Signals
Expected validation is Clippy UI coverage for `SHOULD_IMPLEMENT_TRAIT, TRAIT_METHODS`, including positive examples, negative lookalikes, macro/span cases, and suggestion stderr stability. Build signals are successful compilation of this lint module against rustc private APIs plus compiletest output for applicability and multipart suggestions.
