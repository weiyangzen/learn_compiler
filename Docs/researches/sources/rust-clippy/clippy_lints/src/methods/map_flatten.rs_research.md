# Research: sources/rust-clippy/clippy_lints/src/methods/map_flatten.rs

## Purpose
`map_flatten.rs` detects `map(...).flatten()` and suggests `filter_map`, `flat_map`, or `and_then`. The file is part of Clippy's `methods` lint area and reports through `MAP_FLATTEN`.

## Important APIs/Data Structures
Entry points: `check`. Notable helpers: `try_get_caller_ty_name_and_method_name`, `is_map_to_option`. Diagnostics are emitted with `span_lint_and_sugg`. Suggestion applicability values used here include `MachineApplicable`, `Unspecified`.

## Control Flow
The control path starts from `check`, then layers guards for type-checking results, and comment-aware applicability. After the HIR and type predicates match, the file constructs snippets or multipart edits and emits the relevant lint. Recognizable control-flow behaviors in this source include: emits a direct replacement suggestion when spans and snippets are reliable, and marks mechanically safe rewrites where the source pattern is fully recognized.

## Dependencies
Top-level dependencies come from `clippy_utils`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `rustc_middle`, `rustc_span`, `super`. The file relies on diagnostic symbols such as `Iterator`, `Option`, `Result`. These imports connect the lint to rustc HIR/type data, Clippy helper utilities, and standard-library diagnostic item names.

## Integration Points
The methods dispatcher calls this checker when it has already recognized the surrounding method-chain shape for `map_flatten`. It reports through `MAP_FLATTEN`, so lint registration, levels, documentation, and UI tests are managed by the parent methods lint module. Type integration is centered on `Iterator`, `Option`, `Result`, preventing lookalike user methods from triggering most rewrites.

## Risks
Some suggestions are intentionally downgraded because the rewrite can affect type inference, ownership, mutability, side effects, formatting, or API availability.

## Test/Build Signals
UI tests should exercise both matching and nonmatching method chains, including custom methods with the same names where type guards should suppress the lint. Suggestion tests should verify spans, snippets, and applicability markings, especially around comments and macro expansions. Build signals are successful resolution of `clippy_utils`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `rustc_middle`, `rustc_span`, `super` and continued availability of the diagnostic symbols `Iterator`, `Option`, `Result`.
