# Research: sources/rust-clippy/clippy_lints/src/methods/from_iter_instead_of_collect.rs

## Purpose
`from_iter_instead_of_collect.rs` detects `FromIterator::from_iter(iter)` and suggests `iter.collect::<T>()`. The file is part of Clippy's `methods` lint area and reports through `FROM_ITER_INSTEAD_OF_COLLECT`.

## Important APIs/Data Structures
Entry points: `check`. Notable helpers: `build_full_type`. Diagnostics are emitted with `span_lint_and_sugg`. Suggestion applicability values used here include `MaybeIncorrect`.

## Control Flow
The control path starts from `check`, then layers guards for path and associated-item resolution, trait implementation checks, type-checking results, and conservative applicability. After the HIR and type predicates match, the file constructs snippets or multipart edits and emits the relevant lint. Recognizable control-flow behaviors in this source include: emits a direct replacement suggestion when spans and snippets are reliable, downgrades rewrites where semantics or inference may change, and confirms the relevant standard trait relationship instead of relying on method names alone.

## Dependencies
Top-level dependencies come from `std`, `clippy_utils`, `rustc_ast`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `rustc_middle`, `super`. The file relies on diagnostic symbols such as `Iterator`, `from_iter_fn`. These imports connect the lint to rustc HIR/type data, Clippy helper utilities, and standard-library diagnostic item names.

## Integration Points
The methods dispatcher calls this checker when it has already recognized the surrounding method-chain shape for `from_iter_instead_of_collect`. It reports through `FROM_ITER_INSTEAD_OF_COLLECT`, so lint registration, levels, documentation, and UI tests are managed by the parent methods lint module. Type integration is centered on `Iterator`, preventing lookalike user methods from triggering most rewrites.

## Risks
Some suggestions are intentionally downgraded because the rewrite can affect type inference, ownership, mutability, side effects, formatting, or API availability.

## Test/Build Signals
UI tests should exercise both matching and nonmatching method chains, including custom methods with the same names where type guards should suppress the lint. Build signals are successful resolution of `std`, `clippy_utils`, `rustc_ast`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `rustc_middle`, `super` and continued availability of the diagnostic symbols `Iterator`, `from_iter_fn`.
