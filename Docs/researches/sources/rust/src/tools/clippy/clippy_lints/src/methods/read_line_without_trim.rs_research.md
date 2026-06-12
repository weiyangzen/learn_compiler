# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/read_line_without_trim.rs

## Purpose
Warns when `stdin().read_line` output is parsed or compared before trimming the retained newline.

## Important APIs/Data Structures
functions `expr_is_string_literal_without_trailing_newline`, `parse_fails_on_trailing_newline`, `check`. Primary lint constants or diagnostic targets observed in the file: `READ_LINE_WITHOUT_TRIM`.

## Control Flow
The methods pass supplies a prefiltered HIR shape to the local entry point. The checker then narrows by resolved type or diagnostic item, inspects local expression structure with the helpers above, and emits `READ_LINE_WITHOUT_TRIM` through span_lint_and_then. Control is intentionally early-return based so unrelated methods or uncertain shapes stay silent.

## Dependencies
Imports are rooted in std, clippy_utils, rustc_ast, rustc_errors, rustc_hir, rustc_lint, rustc_middle, super. The file relies on rustc HIR/typeck data for method resolution and on `clippy_utils` for diagnostics, snippets, symbols, and reusable semantic predicates.

## Integration Points
This file is a leaf checker under `clippy_lints::methods`; it is invoked by the central methods dispatcher only after the surrounding method name/chain has been recognized. Its observable integration contract is emitting `READ_LINE_WITHOUT_TRIM` without mutating shared lint configuration or progress state.

## Risks
Main risks are false positives from over-broad pattern matching and invalid suggestions when evaluation order, ownership, type inference, or macro hygiene matters. Local safeguards visible in the source include machine-applicable suggestions, constant evaluation, HIR visitor traversal.

## Test/Build Signals
Expected validation is Clippy UI coverage for `READ_LINE_WITHOUT_TRIM`, including positive examples, negative lookalikes, macro/span cases, and suggestion stderr stability. Build signals are successful compilation of this lint module against rustc private APIs plus compiletest output for applicability and multipart suggestions.
