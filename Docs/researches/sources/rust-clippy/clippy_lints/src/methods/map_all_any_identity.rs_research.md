# Research: sources/rust-clippy/clippy_lints/src/methods/map_all_any_identity.rs

## Purpose
`map_all_any_identity.rs` detects `.map(f).all(identity)` and `.map(f).any(identity)` and suggests pushing `f` into the terminal method. The file is part of Clippy's `methods` lint area and reports through `MAP_ALL_ANY_IDENTITY`.

## Important APIs/Data Structures
Entry points: `check`. Diagnostics are emitted with `span_lint_and_then`. Suggestion applicability values used here include `MachineApplicable`.

## Control Flow
The control path starts from `check`, then layers guards for no unusual helper categories beyond standard HIR/type inspection. After the HIR and type predicates match, the file constructs snippets or multipart edits and emits the relevant lint. Recognizable control-flow behaviors in this source include: builds richer diagnostics with notes, help, or multipart suggestions, and marks mechanically safe rewrites where the source pattern is fully recognized.

## Dependencies
Top-level dependencies come from `clippy_utils`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `rustc_span`, `super`. The file relies on diagnostic symbols such as `Iterator`. These imports connect the lint to rustc HIR/type data, Clippy helper utilities, and standard-library diagnostic item names.

## Integration Points
The methods dispatcher calls this checker when it has already recognized the surrounding method-chain shape for `map_all_any_identity`. It reports through `MAP_ALL_ANY_IDENTITY`, so lint registration, levels, documentation, and UI tests are managed by the parent methods lint module. Type integration is centered on `Iterator`, preventing lookalike user methods from triggering most rewrites.

## Risks
The main risk is false positives from matching only method names; this file mitigates that with type, trait, or diagnostic-item checks before emitting.

## Test/Build Signals
UI tests should exercise both matching and nonmatching method chains, including custom methods with the same names where type guards should suppress the lint. Suggestion tests should verify spans, snippets, and applicability markings, especially around comments and macro expansions. Build signals are successful resolution of `clippy_utils`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `rustc_span`, `super` and continued availability of the diagnostic symbols `Iterator`.
