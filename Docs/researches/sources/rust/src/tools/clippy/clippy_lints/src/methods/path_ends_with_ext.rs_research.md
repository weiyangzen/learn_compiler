# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/path_ends_with_ext.rs

## Purpose
Detects `Path::ends_with(".ext")` patterns that likely meant to check a file extension.

## Important APIs/Data Structures
functions `check`; constants `DEFAULT_ALLOWED_DOTFILES`. Primary lint constants or diagnostic targets observed in the file: `DEFAULT_ALLOWED_DOTFILES, OPTION_RESULT_IS_VARIANT_AND, PATH_ENDS_WITH_EXT`.

## Control Flow
The methods pass supplies a prefiltered HIR shape to the local entry point. The checker then narrows by resolved type or diagnostic item, inspects local expression structure with the helpers above, and emits `DEFAULT_ALLOWED_DOTFILES, OPTION_RESULT_IS_VARIANT_AND, PATH_ENDS_WITH_EXT` through span_lint_and_sugg. Control is intentionally early-return based so unrelated methods or uncertain shapes stay silent.

## Dependencies
Imports are rooted in super, clippy_utils, rustc_ast, rustc_data_structures, rustc_errors, rustc_hir, rustc_lint, std. The file relies on rustc HIR/typeck data for method resolution and on `clippy_utils` for diagnostics, snippets, symbols, and reusable semantic predicates.

## Integration Points
This file is a leaf checker under `clippy_lints::methods`; it is invoked by the central methods dispatcher only after the surrounding method name/chain has been recognized. Its observable integration contract is emitting `DEFAULT_ALLOWED_DOTFILES, OPTION_RESULT_IS_VARIANT_AND, PATH_ENDS_WITH_EXT` without mutating shared lint configuration or progress state.

## Risks
Main risks are false positives from over-broad pattern matching and invalid suggestions when evaluation order, ownership, type inference, or macro hygiene matters. Local safeguards visible in the source include MSRV gates, MaybeIncorrect suggestions, macro-span filtering.

## Test/Build Signals
Expected validation is Clippy UI coverage for `DEFAULT_ALLOWED_DOTFILES, OPTION_RESULT_IS_VARIANT_AND, PATH_ENDS_WITH_EXT`, including positive examples, negative lookalikes, macro/span cases, and suggestion stderr stability. Build signals are successful compilation of this lint module against rustc private APIs plus compiletest output for applicability and multipart suggestions.
