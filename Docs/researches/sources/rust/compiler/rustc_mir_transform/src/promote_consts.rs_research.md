# Research: sources/rust/compiler/rustc_mir_transform/src/promote_consts.rs

## Purpose
`promote_consts.rs` implements `PromoteTemps`, the required pass that extracts promotable borrows of constant rvalues into separate promoted MIR bodies, allowing `'static` promotion while preserving required const evaluation.

## Important APIs/Data Structures
Key data structures are `PromoteTemps<'tcx>`, `TempState`, `Candidate`, `Collector`, `Validator`, `Promoter`, and `Unpromotable`. `PromoteTemps` stores generated promoted bodies in a `Cell<IndexVec<Promoted, Body<'tcx>>>`. `TempState` tracks single-definition temps, uses, validation state, and promoted-out temps.

## Control Flow
`run_pass` skips errorful and already-promoted bodies, builds a `ConstCx`, collects temp states and reference candidates, validates candidates, promotes them, then stores the promoted fragments. Collection walks reverse postorder, finding direct temp stores/uses and `Rvalue::Ref` roots. Validation rejects temps needing drop, interior-mutability shared borrows, unsafe borrow kinds, bad projections, runtime checks, thread-local refs, pointer-exposure casts, unsafe divisions, and calls that are not promotable or promotion-safe. Promotion builds a new `Body`, recursively copies or moves temp initializers into it, rewrites the source to use a promoted `Const::Unevaluated`, records required consts, inserts helper reference statements, and removes promoted-out assignments/storage/drops from the original MIR.

## Dependencies
The pass depends on const-eval qualification (`qualifs`), `ConstCx`, MIR visitors, type/layout queries, `GenericArgs`, `MirPhase::Analysis`, `DefKind`, and `rustc_hir::ConstContext`.

## Integration Points
The pass runs before later runtime lowering and feeds `body.promoted_fragments`/promoted MIR consumers. It also updates `required_consts` so failing promoted calls are not silently ignored.

## Risks
Promotion can hide move-analysis errors if dominance assumptions are wrong. Over-promoting fallible calls in dead code can introduce compile-time errors; under-promoting can regress promotion behavior. Query cycles are avoided by not evaluating inline consts too early.

## Test/Build Signals
Signals include UI tests for temporary lifetime extension, promoted MIR dumps, const/static initializer behavior, required-const failures, borrow-checking query-cycle regressions, and validation of generated promoted bodies.
