# Research: sources/rust-clippy/clippy_lints/src/methods/filter_map_identity.rs

## Purpose
`filter_map_identity.rs` detects identity functions passed to `filter_map` and suggests `flatten`. The file is part of Clippy's `methods` lint area and reports through `FILTER_MAP_IDENTITY`.

## Important APIs/Data Structures
Entry points: `check`. Notable helpers: `is_identity`. Diagnostics are emitted with `span_lint_and_sugg`. Suggestion applicability values used here include `MachineApplicable`, `Unspecified`.

## Control Flow
The control path starts from `check`, then layers guards for method-call pattern matching. After the HIR and type predicates match, the file constructs snippets or multipart edits and emits the relevant lint. Recognizable control-flow behaviors in this source include: emits a direct replacement suggestion when spans and snippets are reliable, marks mechanically safe rewrites where the source pattern is fully recognized, and matches chained method-call shapes before applying a lint.

## Dependencies
Top-level dependencies come from `clippy_utils`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `rustc_span`, `super`. The file relies on diagnostic symbols such as `Iterator`. These imports connect the lint to rustc HIR/type data, Clippy helper utilities, and standard-library diagnostic item names.

## Integration Points
The methods dispatcher calls this checker when it has already recognized the surrounding method-chain shape for `filter_map_identity`. It reports through `FILTER_MAP_IDENTITY`, so lint registration, levels, documentation, and UI tests are managed by the parent methods lint module. Type integration is centered on `Iterator`, preventing lookalike user methods from triggering most rewrites.

## Risks
Some suggestions are intentionally downgraded because the rewrite can affect type inference, ownership, mutability, side effects, formatting, or API availability.

## Test/Build Signals
UI tests should exercise both matching and nonmatching method chains, including custom methods with the same names where type guards should suppress the lint. Suggestion tests should verify spans, snippets, and applicability markings, especially around comments and macro expansions. Build signals are successful resolution of `clippy_utils`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `rustc_span`, `super` and continued availability of the diagnostic symbols `Iterator`.
