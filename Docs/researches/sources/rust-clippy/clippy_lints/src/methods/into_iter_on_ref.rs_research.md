# Research: sources/rust-clippy/clippy_lints/src/methods/into_iter_on_ref.rs

## Purpose
`into_iter_on_ref.rs` detects `.into_iter()` on references and suggests `iter` or `iter_mut`. The file is part of Clippy's `methods` lint area and reports through `INTO_ITER_ON_REF`.

## Important APIs/Data Structures
Entry points: `check`. Notable helpers: `ty_has_iter_method`. Diagnostics are emitted with `span_lint_and_sugg`. Suggestion applicability values used here include `MachineApplicable`.

## Control Flow
The control path starts from `check`, then layers guards for type-checking results. After the HIR and type predicates match, the file constructs snippets or multipart edits and emits the relevant lint. Recognizable control-flow behaviors in this source include: emits a direct replacement suggestion when spans and snippets are reliable, and marks mechanically safe rewrites where the source pattern is fully recognized.

## Dependencies
Top-level dependencies come from `clippy_utils`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `rustc_middle`, `rustc_span`, `super`. The file relies on diagnostic symbols such as `IntoIterator`. These imports connect the lint to rustc HIR/type data, Clippy helper utilities, and standard-library diagnostic item names.

## Integration Points
The methods dispatcher calls this checker when it has already recognized the surrounding method-chain shape for `into_iter_on_ref`. It reports through `INTO_ITER_ON_REF`, so lint registration, levels, documentation, and UI tests are managed by the parent methods lint module. Type integration is centered on `IntoIterator`, preventing lookalike user methods from triggering most rewrites.

## Risks
Mutability and borrow interactions are a key risk for the suggested replacements.

## Test/Build Signals
UI tests should exercise both matching and nonmatching method chains, including custom methods with the same names where type guards should suppress the lint. Suggestion tests should verify spans, snippets, and applicability markings, especially around comments and macro expansions. Build signals are successful resolution of `clippy_utils`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `rustc_middle`, `rustc_span`, `super` and continued availability of the diagnostic symbols `IntoIterator`.
