# Research: sources/rust-clippy/clippy_lints/src/methods/get_last_with_len.rs

## Purpose
`get_last_with_len.rs` detects `get(x.len() - 1)` and suggests `last` or `back`. The file is part of Clippy's `methods` lint area and reports through `GET_LAST_WITH_LEN`.

## Important APIs/Data Structures
Entry points: `check`. Diagnostics are emitted with `span_lint_and_sugg`. Suggestion applicability values used here include `MachineApplicable`.

## Control Flow
The control path starts from `check`, then layers guards for method-call pattern matching, spanless expression equivalence, and type-checking results. After the HIR and type predicates match, the file constructs snippets or multipart edits and emits the relevant lint. Recognizable control-flow behaviors in this source include: emits a direct replacement suggestion when spans and snippets are reliable, marks mechanically safe rewrites where the source pattern is fully recognized, and matches chained method-call shapes before applying a lint.

## Dependencies
Top-level dependencies come from `clippy_utils`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `rustc_middle`, `rustc_span`, `super`. The file relies on diagnostic symbols such as `VecDeque`, `len`. These imports connect the lint to rustc HIR/type data, Clippy helper utilities, and standard-library diagnostic item names.

## Integration Points
The methods dispatcher calls this checker when it has already recognized the surrounding method-chain shape for `get_last_with_len`. It reports through `GET_LAST_WITH_LEN`, so lint registration, levels, documentation, and UI tests are managed by the parent methods lint module. Type integration is centered on `VecDeque`, preventing lookalike user methods from triggering most rewrites.

## Risks
The source checks side effects and early returns to avoid changing evaluation count or control flow.

## Test/Build Signals
UI tests should exercise both matching and nonmatching method chains, including custom methods with the same names where type guards should suppress the lint. Suggestion tests should verify spans, snippets, and applicability markings, especially around comments and macro expansions. Build signals are successful resolution of `clippy_utils`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `rustc_middle`, `rustc_span`, `super` and continued availability of the diagnostic symbols `VecDeque`, `len`.
