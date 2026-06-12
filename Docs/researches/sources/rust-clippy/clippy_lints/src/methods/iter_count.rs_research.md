# Research: sources/rust-clippy/clippy_lints/src/methods/iter_count.rs

## Purpose
`iter_count.rs` detects `.iter().count()` on collections with direct `len`. The file is part of Clippy's `methods` lint area and reports through `ITER_COUNT`.

## Important APIs/Data Structures
Entry points: `check`. Diagnostics are emitted with `span_lint_and_sugg`. Suggestion applicability values used here include `MachineApplicable`.

## Control Flow
The control path starts from `check`, then layers guards for type-checking results. After the HIR and type predicates match, the file constructs snippets or multipart edits and emits the relevant lint. Recognizable control-flow behaviors in this source include: emits a direct replacement suggestion when spans and snippets are reliable, and marks mechanically safe rewrites where the source pattern is fully recognized.

## Dependencies
Top-level dependencies come from `super`, `clippy_utils`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `rustc_span`. The file relies on diagnostic symbols such as `BTreeMap`, `BTreeSet`, `BinaryHeap`, `HashMap`, `HashSet`, `LinkedList`, `Vec`, `VecDeque`. These imports connect the lint to rustc HIR/type data, Clippy helper utilities, and standard-library diagnostic item names.

## Integration Points
The methods dispatcher calls this checker when it has already recognized the surrounding method-chain shape for `iter_count`. It reports through `ITER_COUNT`, so lint registration, levels, documentation, and UI tests are managed by the parent methods lint module. Type integration is centered on `BTreeMap`, `HashMap`, `Vec`, `VecDeque`, preventing lookalike user methods from triggering most rewrites.

## Risks
The main risk is false positives from matching only method names; this file mitigates that with type, trait, or diagnostic-item checks before emitting.

## Test/Build Signals
UI tests should exercise both matching and nonmatching method chains, including custom methods with the same names where type guards should suppress the lint. Suggestion tests should verify spans, snippets, and applicability markings, especially around comments and macro expansions. Build signals are successful resolution of `super`, `clippy_utils`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `rustc_span` and continued availability of the diagnostic symbols `BTreeMap`, `BTreeSet`, `BinaryHeap`, `HashMap`, `HashSet`, `LinkedList`, `Vec`, `VecDeque`.
