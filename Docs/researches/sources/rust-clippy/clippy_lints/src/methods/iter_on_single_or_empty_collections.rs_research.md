# Research: sources/rust-clippy/clippy_lints/src/methods/iter_on_single_or_empty_collections.rs

## Purpose
`iter_on_single_or_empty_collections.rs` detects iteration over literal single-item or empty collections and suggests `iter::once` or `iter::empty`. The file is part of Clippy's `methods` lint area and reports through `ITER_ON_EMPTY_COLLECTIONS`, `ITER_ON_SINGLE_ITEMS`.

## Important APIs/Data Structures
Entry points: `check`. Notable helpers: `ref_prefix`, `is_arg_ty_unified_in_fn`. Local data structures: `IterType`. Diagnostics are emitted with `span_lint_and_sugg`. Suggestion applicability values used here include `MaybeIncorrect`.

## Control Flow
The control path starts from `check`, then layers guards for closure-body inspection, method-call pattern matching, type-checking results, and conservative applicability. After the HIR and type predicates match, the file constructs snippets or multipart edits and emits the relevant lint. Recognizable control-flow behaviors in this source include: emits a direct replacement suggestion when spans and snippets are reliable, downgrades rewrites where semantics or inference may change, opens closure bodies and compares parameters, returned expressions, or captures, and matches chained method-call shapes before applying a lint.

## Dependencies
Top-level dependencies come from `std`, `clippy_utils`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `rustc_middle`, `rustc_span`, `super`. The file relies on diagnostic symbols such as `into_iter`, `iter`, `iter_mut`. These imports connect the lint to rustc HIR/type data, Clippy helper utilities, and standard-library diagnostic item names.

## Integration Points
The methods dispatcher calls this checker when it has already recognized the surrounding method-chain shape for `iter_on_single_or_empty_collections`. It reports through `ITER_ON_EMPTY_COLLECTIONS`, `ITER_ON_SINGLE_ITEMS`, so lint registration, levels, documentation, and UI tests are managed by the parent methods lint module. The checker uses `std_or_core` when it needs to generate paths valid for both `std` and `core` contexts.

## Risks
Some suggestions are intentionally downgraded because the rewrite can affect type inference, ownership, mutability, side effects, formatting, or API availability.

## Test/Build Signals
UI tests should exercise both matching and nonmatching method chains, including custom methods with the same names where type guards should suppress the lint. Closure-shape tests should include simple closures, block bodies, captures, and parameter patterns that almost match but should be rejected. Build signals are successful resolution of `std`, `clippy_utils`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `rustc_middle`, `rustc_span`, `super` and continued availability of the diagnostic symbols `into_iter`, `iter`, `iter_mut`.
