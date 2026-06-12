# Research: sources/rust-clippy/clippy_lints/src/methods/drain_collect.rs

## Purpose
`drain_collect.rs` detects full `drain(..).collect()` transfers that can be expressed as `mem::take`. The file is part of Clippy's `methods` lint area and reports through `DRAIN_COLLECT`.

## Important APIs/Data Structures
Entry points: `check_vec`, `check_string`, `check_collections`, `check`. Notable helpers: `types_match_diagnostic_item`. Diagnostics are emitted with `span_lint_and_sugg`. Suggestion applicability values used here include `MachineApplicable`.

## Control Flow
The control path starts from `check_vec`, `check_string`, `check_collections`, `check`, then layers guards for path and associated-item resolution, and type-checking results. After the HIR and type predicates match, the file constructs snippets or multipart edits and emits the relevant lint. Recognizable control-flow behaviors in this source include: emits a direct replacement suggestion when spans and snippets are reliable, and marks mechanically safe rewrites where the source pattern is fully recognized.

## Dependencies
Top-level dependencies come from `crate`, `clippy_utils`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `rustc_middle`, `rustc_span`. The file relies on diagnostic symbols such as `BinaryHeap`, `HashMap`, `HashSet`, `Vec`, `VecDeque`. These imports connect the lint to rustc HIR/type data, Clippy helper utilities, and standard-library diagnostic item names.

## Integration Points
The methods dispatcher calls this checker when it has already recognized the surrounding method-chain shape for `drain_collect`. It reports through `DRAIN_COLLECT`, so lint registration, levels, documentation, and UI tests are managed by the parent methods lint module. Type integration is centered on `HashMap`, `Vec`, `VecDeque`, preventing lookalike user methods from triggering most rewrites. The checker uses `std_or_core` when it needs to generate paths valid for both `std` and `core` contexts.

## Risks
The main risk is false positives from matching only method names; this file mitigates that with type, trait, or diagnostic-item checks before emitting.

## Test/Build Signals
UI tests should exercise both matching and nonmatching method chains, including custom methods with the same names where type guards should suppress the lint. Suggestion tests should verify spans, snippets, and applicability markings, especially around comments and macro expansions. Build signals are successful resolution of `crate`, `clippy_utils`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `rustc_middle`, `rustc_span` and continued availability of the diagnostic symbols `BinaryHeap`, `HashMap`, `HashSet`, `Vec`, `VecDeque`.
