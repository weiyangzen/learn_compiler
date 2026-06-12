# Research: sources/rust-clippy/clippy_lints/src/methods/iter_overeager_cloned.rs

## Purpose
`iter_overeager_cloned.rs` detects iterator chains where `.cloned()` is unnecessary or should be moved later. The file is part of Clippy's `methods` lint area and reports through `ITER_OVEREAGER_CLONED`, `REDUNDANT_ITER_CLONED`.

## Important APIs/Data Structures
Entry points: `check`. Notable helpers: `param_captured_by_move_block`, `consume`, `use_cloned`, `borrow`, `mutate`, `fake_read`. Local data structures: `MoveDelegate`, `Op`. Diagnostics are emitted with `span_lint_and_then`. Suggestion applicability values used here include `MachineApplicable`, `MaybeIncorrect`.

## Control Flow
The control path starts from `check`, then layers guards for closure-body inspection, trait implementation checks, type-checking results, HIR expression visiting, and conservative applicability. After the HIR and type predicates match, the file constructs snippets or multipart edits and emits the relevant lint. Recognizable control-flow behaviors in this source include: builds richer diagnostics with notes, help, or multipart suggestions, marks mechanically safe rewrites where the source pattern is fully recognized, downgrades rewrites where semantics or inference may change, opens closure bodies and compares parameters, returned expressions, or captures, and confirms the relevant standard trait relationship instead of relying on method names alone.

## Dependencies
Top-level dependencies come from `clippy_utils`, `core`, `rustc_ast`, `rustc_errors`, `rustc_hir`, `rustc_hir_typeck`, `rustc_lint`, `rustc_middle`, `rustc_span`, `super`. The file relies on diagnostic symbols such as `IntoIterator`, `Item`, `Iterator`. These imports connect the lint to rustc HIR/type data, Clippy helper utilities, and standard-library diagnostic item names.

## Integration Points
The methods dispatcher calls this checker when it has already recognized the surrounding method-chain shape for `iter_overeager_cloned`. It reports through `ITER_OVEREAGER_CLONED`, `REDUNDANT_ITER_CLONED`, so lint registration, levels, documentation, and UI tests are managed by the parent methods lint module. Type integration is centered on `IntoIterator`, `Iterator`, preventing lookalike user methods from triggering most rewrites.

## Risks
Some suggestions are intentionally downgraded because the rewrite can affect type inference, ownership, mutability, side effects, formatting, or API availability. Mutability and borrow interactions are a key risk for the suggested replacements.

## Test/Build Signals
UI tests should exercise both matching and nonmatching method chains, including custom methods with the same names where type guards should suppress the lint. Closure-shape tests should include simple closures, block bodies, captures, and parameter patterns that almost match but should be rejected. Suggestion tests should verify spans, snippets, and applicability markings, especially around comments and macro expansions. Build signals are successful resolution of `clippy_utils`, `core`, `rustc_ast`, `rustc_errors`, `rustc_hir`, `rustc_hir_typeck`, `rustc_lint`, `rustc_middle`, `rustc_span`, `super` and continued availability of the diagnostic symbols `IntoIterator`, `Item`, `Iterator`.
