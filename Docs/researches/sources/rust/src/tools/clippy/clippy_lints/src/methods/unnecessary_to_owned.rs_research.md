# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/unnecessary_to_owned.rs

## Purpose
Detects unnecessary allocation or cloning through owned-conversion methods when borrowing satisfies the use site.

## Important APIs/Data Structures
functions `check`, `check_addr_of_expr`, `check_into_iter_call_arg`, `check_string_from_utf8`, `check_split_call_arg`, `get_fn_name_and_arg`, `check_other_call_arg`, `skip_addr_of_ancestors`, `get_callee_generic_args_and_args`, `get_input_traits_and_projections`. Primary lint constants or diagnostic targets observed in the file: `FIXME, ITERATOR_COPIED, UNNECESSARY_TO_OWNED`.

## Control Flow
The methods pass supplies a prefiltered HIR shape to the local entry point. The checker then narrows by resolved type or diagnostic item, inspects local expression structure with the helpers above, and emits `FIXME, ITERATOR_COPIED, UNNECESSARY_TO_OWNED` through span_lint_and_sugg, span_lint_and_then. Control is intentionally early-return based so unrelated methods or uncertain shapes stay silent.

## Dependencies
Imports are rooted in super, clippy_utils, rustc_errors, rustc_hir, rustc_infer, rustc_lint, rustc_middle, rustc_span, rustc_trait_selection. The file relies on rustc HIR/typeck data for method resolution and on `clippy_utils` for diagnostics, snippets, symbols, and reusable semantic predicates.

## Integration Points
This file is a leaf checker under `clippy_lints::methods`; it is invoked by the central methods dispatcher only after the surrounding method name/chain has been recognized. Its observable integration contract is emitting `FIXME, ITERATOR_COPIED, UNNECESSARY_TO_OWNED` without mutating shared lint configuration or progress state.

## Risks
Main risks are false positives from over-broad pattern matching and invalid suggestions when evaluation order, ownership, type inference, or macro hygiene matters. Local safeguards visible in the source include MSRV gates, MaybeIncorrect suggestions, machine-applicable suggestions, macro-span filtering, constant evaluation, MIR usage analysis.

## Test/Build Signals
Expected validation is Clippy UI coverage for `FIXME, ITERATOR_COPIED, UNNECESSARY_TO_OWNED`, including positive examples, negative lookalikes, macro/span cases, and suggestion stderr stability. Build signals are successful compilation of this lint module against rustc private APIs plus compiletest output for applicability and multipart suggestions.
