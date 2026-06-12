# Research: sources/rust/compiler/rustc_mir_transform/src/lint_tail_expr_drop_order.rs

## Purpose
`lint_tail_expr_drop_order.rs` implements the `tail_expr_drop_order` compatibility lint. It detects pre-2024-edition MIR patterns where tail-expression temporaries with significant destructors will be dropped earlier in Rust 2024 relative to other locals with significant destructors.

## Important APIs/Data Structures
- `run_lint(tcx, def_id, body)` is the lint entry point called after promotion.
- `BackwardIncompatibleDropHint` statements identify candidate places whose drop timing changes.
- `DropsReachable` performs forward CFG exploration from BID blocks to the actual drop point, collecting intervening drops.
- `MoveData` and `MaybeInitializedPlaces` determine whether a `Drop` terminator is effective on a path.
- `MovePathIndexAtBlock` caches per-block drop lookup results.
- `TailExprDropOrderLint`, `LocalLabel`, and `DestructorLabel` define the diagnostic and ordered subdiagnostics.

## Control Flow
The lint skips synthetic coroutine bodies, Rust 2024 bodies, and globally disabled lint cases. It scans statements for `BackwardIncompatibleDropHint` and keeps only places whose type contains significant destructors. For each block with candidates, it uses `DropsReachable` to follow successors, skip cleanup blocks, collect reachable effective drops before the candidate's current drop point, and remember a drop span.

Collected drops are filtered to remove return values, closure captures, descendants of BID places, types without significant destructors, and same-local noise when all BIDs point into one local. If observable drops remain, the lint assigns user-friendly names, gathers destructor spans or dynamic-trait notes, determines a lint root, and emits `TAIL_EXPR_DROP_ORDER`.

## Dependencies
- MIR body, place, statement, terminator, source scope, and `MirDumper` APIs.
- Move-path and initialization dataflow from `rustc_mir_dataflow`.
- Significant-drop-order helpers `extract_component_with_significant_dtor` and `ty_dtor_span`.
- `rustc_errors` diagnostic/subdiagnostic traits and `rustc_session::lint`.
- Fx and unordered collections for deterministic diagnostics and type/drop caches.

## Integration Points
- Declared in `lib.rs` as `mod lint_tail_expr_drop_order`.
- Called from `mir_promoted` after promotion and coverage instrumentation, before promoted fragments are extracted.
- Uses source-scope lint roots and `body.var_debug_info` to attach diagnostics to user-visible bindings.
- Dumps MIR under the `"lint_tail_expr_drop_order"` dumper name when MIR dumping is enabled.

## Risks
- Early MIR drop terminators are not definitive until drop elaboration, so the lint must consult maybe-initialized dataflow.
- Source scopes may point to broad spans; the code notes `drop_span` can be imprecise.
- Destructor significance filtering is intentionally conservative and ecosystem-focused.
- Path exploration caches mutable bitsets through `Rc<RefCell<_>>`; incorrect propagation could over- or under-report observed drops.
- Closure-like bodies and return values require special filtering to avoid misleading order-change reports.

## Test/Build Signals
- Edition compatibility UI tests should emit the lint only before Rust 2024.
- Tests should include significant concrete destructors, trait-object destructor notes, return values, closure captures, partial moves, and non-droppy types.
- MIR dump output is available when the lint-specific dumper is enabled.
- The lint should be absent when `TAIL_EXPR_DROP_ORDER` is known not to run.
