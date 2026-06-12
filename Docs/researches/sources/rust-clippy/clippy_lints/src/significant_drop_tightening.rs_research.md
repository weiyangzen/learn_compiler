# Research: sources/rust-clippy/clippy_lints/src/significant_drop_tightening.rs

## Purpose
Implements the `SIGNIFICANT_DROP_TIGHTENING` nursery lint. It looks for locals whose type, field, generic argument, reference target, pointer target, array element, or slice element is marked with `#[clippy::has_significant_drop]`, then warns when the value remains live past its last meaningful use and an expensive statement follows before the enclosing scope ends.

## Important APIs/Data Structures
The public pass is `SignificantDropTightening<'tcx>`, registered with `impl_lint_pass!`. It stores an `FxIndexMap<HirId, AuxParamsAttr>` for tracked locals and an `FxHashMap<Ty<'tcx>, bool>` cache for significant-drop type checks. `AttrChecker` recursively normalizes types and searches for `has_significant_drop`. `StmtsChecker` is a HIR visitor that records first and last tracked uses. `AuxParams` carries current block/statement state, while `AuxParamsAttr` stores counters, spans, binding identifiers, and whether costly work follows.

## Control Flow
`check_fn` clears per-function state, seeds a dummy statement around the body expression, and visits the function body. `StmtsChecker::visit_block` updates the current block and statement for each statement and tail expression, then calls `manage_has_expensive_expr_after_last_attr`. `visit_expr` creates a tracking entry when a significant-drop expression initializes a binding, or updates an existing tracked local when it is later referenced. After traversal, `check_fn` emits either a merge suggestion for single-use temporaries or a `drop(local)` insertion after the last use.

## Dependencies
The lint depends on HIR traversal, type normalization, builtin attribute lookup, Clippy source snippets, indentation helpers, `expr_or_init`, local-resolution helpers, and rustc diagnostic APIs. It uses `FxIndexMap` for stable report order and `FxHashMap` for recursive type-cache performance.

## Integration Points
It integrates with Clippy's late lint framework and the `#[clippy::has_significant_drop]` attribute contract. It relies on diagnostic item `mem_drop` to detect explicit `drop(x)` calls and avoid recommending a redundant drop after the user already releases the value.

## Risks
False positives depend on the heuristic definition of "expensive" statements: literals and paths are treated as inexpensive, while most other statements count. Suggestions are marked `MaybeIncorrect` because merging statements or inserting `drop` can affect evaluation order, borrow scopes, or readability. Recursive type inspection must respect the compiler recursion limit.

## Test/Build Signals
No inline unit tests are present. Build coverage comes from compiling against rustc HIR/type APIs and Clippy lint registration; behavioral confidence should come from Clippy UI tests for significant-drop tightening and suggestion output.
