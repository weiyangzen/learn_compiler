# Research: sources/rust-clippy/clippy_lints/src/methods/collapsible_str_replace.rs

## Purpose
`collapsible_str_replace.rs` detects consecutive `str::replace` calls that can be collapsed into one replace call with multiple character patterns. The file is part of Clippy's `methods` lint area and reports through `COLLAPSIBLE_STR_REPLACE`.

## Important APIs/Data Structures
Entry points: `check`, `check_consecutive_replace_calls`. Notable helpers: `collect_replace_calls`. Local data structures: `ReplaceMethods`. Diagnostics are emitted with `span_lint_and_sugg`. Suggestion applicability values used here include `MachineApplicable`.

## Control Flow
The control path starts from `check`, `check_consecutive_replace_calls`, then layers guards for type-checking results, parent-expression inspection, and HIR expression visiting. After the HIR and type predicates match, the file constructs snippets or multipart edits and emits the relevant lint. Recognizable control-flow behaviors in this source include: emits a direct replacement suggestion when spans and snippets are reliable, and marks mechanically safe rewrites where the source pattern is fully recognized.

## Dependencies
Top-level dependencies come from `clippy_utils`, `core`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `std`, `super`. The file relies on diagnostic symbols such as `replace`. These imports connect the lint to rustc HIR/type data, Clippy helper utilities, and standard-library diagnostic item names.

## Integration Points
The methods dispatcher calls this checker when it has already recognized the surrounding method-chain shape for `collapsible_str_replace`. It reports through `COLLAPSIBLE_STR_REPLACE`, so lint registration, levels, documentation, and UI tests are managed by the parent methods lint module.

## Risks
The main risk is false positives from matching only method names; this file mitigates that with type, trait, or diagnostic-item checks before emitting.

## Test/Build Signals
UI tests should exercise both matching and nonmatching method chains, including custom methods with the same names where type guards should suppress the lint. Suggestion tests should verify spans, snippets, and applicability markings, especially around comments and macro expansions. Build signals are successful resolution of `clippy_utils`, `core`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `std`, `super` and continued availability of the diagnostic symbols `replace`.
