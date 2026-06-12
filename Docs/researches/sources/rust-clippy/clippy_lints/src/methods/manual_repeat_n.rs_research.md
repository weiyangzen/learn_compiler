# Research: sources/rust-clippy/clippy_lints/src/methods/manual_repeat_n.rs

## Purpose
`manual_repeat_n.rs` detects `repeat(x).take(n)` and suggests `repeat_n`. The file is part of Clippy's `methods` lint area and reports through `MANUAL_REPEAT_N`.

## Important APIs/Data Structures
Entry points: `check`. Diagnostics are emitted with `span_lint_and_sugg`. Suggestion applicability values used here include `MachineApplicable`.

## Control Flow
The control path starts from `check`, then layers guards for MSRV gates, type-checking results, and macro-expansion filtering. After the HIR and type predicates match, the file constructs snippets or multipart edits and emits the relevant lint. Recognizable control-flow behaviors in this source include: gates suggestions on the configured minimum supported Rust version, emits a direct replacement suggestion when spans and snippets are reliable, marks mechanically safe rewrites where the source pattern is fully recognized, and skips macro-expanded code where source edits may not map cleanly.

## Dependencies
Top-level dependencies come from `clippy_utils`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `super`. The file relies on diagnostic symbols such as `Iterator`, `iter_repeat`. These imports connect the lint to rustc HIR/type data, Clippy helper utilities, and standard-library diagnostic item names.

## Integration Points
The methods dispatcher calls this checker when it has already recognized the surrounding method-chain shape for `manual_repeat_n`. It reports through `MANUAL_REPEAT_N`, so lint registration, levels, documentation, and UI tests are managed by the parent methods lint module. Type integration is centered on `Iterator`, preventing lookalike user methods from triggering most rewrites. MSRV integration prevents suggestions for APIs unavailable to the configured Rust version. The checker uses `std_or_core` when it needs to generate paths valid for both `std` and `core` contexts.

## Risks
Macro-origin spans are filtered or treated conservatively because source edits may not map to user code.

## Test/Build Signals
UI tests should exercise both matching and nonmatching method chains, including custom methods with the same names where type guards should suppress the lint. MSRV tests should cover the threshold where the suggested API becomes available. Suggestion tests should verify spans, snippets, and applicability markings, especially around comments and macro expansions. Build signals are successful resolution of `clippy_utils`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `super` and continued availability of the diagnostic symbols `Iterator`, `iter_repeat`.
