# Research: sources/rust-clippy/clippy_lints/src/methods/manual_saturating_arithmetic.rs

## Purpose
`manual_saturating_arithmetic.rs` detects checked arithmetic with min/max fallback and suggests saturating arithmetic. The file is part of Clippy's `methods` lint area and reports through `MANUAL_SATURATING_ARITHMETIC`.

## Important APIs/Data Structures
Entry points: `check_unwrap_or`, `check_sub_unwrap_or_default`, `check`. Notable helpers: `new`, `as_saturating`, `is_min_or_max`, `lit_sign`. Local data structures: `CheckedArith`, `MinMax`, `Sign`. Diagnostics are emitted with `span_lint_and_sugg`. Suggestion applicability values used here include `MachineApplicable`.

## Control Flow
The control path starts from `check_unwrap_or`, `check_sub_unwrap_or_default`, `check`, then layers guards for path and associated-item resolution, and type-checking results. After the HIR and type predicates match, the file constructs snippets or multipart edits and emits the relevant lint. Recognizable control-flow behaviors in this source include: emits a direct replacement suggestion when spans and snippets are reliable, and marks mechanically safe rewrites where the source pattern is fully recognized.

## Dependencies
Top-level dependencies come from `clippy_utils`, `rustc_ast`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `rustc_middle`, `rustc_span`. The file relies on diagnostic symbols such as `MAX`, `MIN`, `checked_add`, `checked_mul`, `checked_sub`, `max_value`, `min_value`. These imports connect the lint to rustc HIR/type data, Clippy helper utilities, and standard-library diagnostic item names.

## Integration Points
The methods dispatcher calls this checker when it has already recognized the surrounding method-chain shape for `manual_saturating_arithmetic`. It reports through `MANUAL_SATURATING_ARITHMETIC`, so lint registration, levels, documentation, and UI tests are managed by the parent methods lint module.

## Risks
The main risk is false positives from matching only method names; this file mitigates that with type, trait, or diagnostic-item checks before emitting.

## Test/Build Signals
UI tests should exercise both matching and nonmatching method chains, including custom methods with the same names where type guards should suppress the lint. Suggestion tests should verify spans, snippets, and applicability markings, especially around comments and macro expansions. Build signals are successful resolution of `clippy_utils`, `rustc_ast`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `rustc_middle`, `rustc_span` and continued availability of the diagnostic symbols `MAX`, `MIN`, `checked_add`, `checked_mul`, `checked_sub`, `max_value`, `min_value`.
