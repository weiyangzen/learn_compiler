# Research: sources/rust/compiler/rustc_mir_transform/src/dataflow_const_prop.rs

## Purpose

`dataflow_const_prop.rs` implements a dataflow-based MIR constant propagation pass. It tracks scalar values for selected places, evaluates simple MIR operations using the interpreter, narrows switch edges when discriminants are known, and patches operands, index projections, and assignments to constants.

## Important APIs and Data Structures

- `DataflowConstProp` implements `crate::MirPass`.
- `ConstAnalysis` implements `rustc_mir_dataflow::Analysis` with domain `State<FlatSet<Scalar>>`.
- `Map`, `PlaceIndex`, `TrackElem`, and `ValueOrPlace` describe tracked place projections.
- `Patch` stores constants for operands before effects and constant assignment replacements.
- `Collector` implements `ResultsVisitor` to collect patch data from analysis states.
- `OperandCollector` records constants for copied/moved places and index locals.
- `BLOCK_LIMIT` and `PLACE_LIMIT` bound cost below MIR opt level 4.

## Control Flow

The pass runs at MIR opt level 3 or higher, skips coroutine bodies, applies size limits unless opt level 4 is used, builds a value-analysis map, runs `ConstAnalysis` to fixpoint, visits reachable results with `Collector`, and applies `Patch` as a CFG-preserving mut visitor. The analysis initializes arguments to top, treats uninitialized/UB as bottom, handles assignments, aggregates, discriminants, scalar casts, unary and binary operations, pointer metadata, call returns, storage live/dead, drops, and switch-int edge selection. The collector turns known scalar or scalar-pair-like state into `Const` values and records them for later replacement.

## Dependencies

The file depends on MIR, `TyCtxt`, type/layout APIs, `rustc_const_eval::interpret` and `DummyMachine`, dataflow framework traits, value-analysis maps, `FlatSet`, `State`, `FxHashMap`, ABI layout details, and tracing/debug formatting.

## Integration Points

This pass is part of MIR optimizations and feeds later simplification/codegen with constants instead of locals. It uses `visit_reachable_results()` to avoid unreachable state pollution. The patcher's `process_projection_elem()` replaces dynamic indexes with `ConstantIndex`, integrating with MIR projection mutation. It deliberately avoids query cycles from coroutines.

## Risks

The pass is limited to scalar propagation and selected aggregate reconstruction; pointer propagation is avoided to preserve identity/provenance. Incorrect bottom/top handling could make reachable code disappear or propagate UB-dependent constants. Interpreter evaluation failures must degrade to top. The cost model depends on tracked-place limits. Assignment replacement must preserve retag behavior where possible. Index propagation assumes the constant can be converted to a target usize and valid `min_length`.

## Test and Build Signals

Relevant signals include MIR-opt tests for scalar arithmetic, casts, discriminants, enums/tuples/struct aggregates, pointer metadata lengths, constant indexes, switches on known constants, storage live/dead, calls, and unpropagatable pointers. Performance tests should watch large functions near block/place limits. Build failures around layout or interpreter APIs indicate tight coupling to const-eval internals.
