# Research: sources/llvm-project/mlir/lib/Dialect/SparseTensor/Transforms/Utils/CodegenEnv.cpp

## Purpose
This file implements `CodegenEnv`, the state object shared by sparsification analysis and code generation. It owns the current `linalg.generic`, sparsification options, `Merger`, `LoopEmitter`, sparse output insertion/expansion state, and scalar/custom reduction bookkeeping.

## Important APIs/data structures
Implemented methods include the constructor, `initTensorExp`, `startEmit`, `genLoopBoundary`, `isAdmissibleTensorExp`, `getLoopVar`, sparse output expansion methods, reduction methods, valid-lex-insert methods, and custom reduction helpers.

Important state includes `latticeMerger`, `loopEmitter`, `sparseOut`, `outerParNest`, `insChain`, expansion buffers/counts, scalar reduction value/expression ids, valid-lex-insert boolean, custom reduction expression id, and the root tensor expression id. Local helpers are `isMaterializing` and `sortDependentLoops`.

## Control Flow
`initTensorExp` asks `Merger` to build the expression tree from the linalg op and rejects inadmissible expressions. `isAdmissibleTensorExp` rejects reduction expressions that negate the output, accepts all-dense outputs and simply dynamic sparse outputs, and otherwise accepts truly dynamic sparse output insertion only when the output materializes from `tensor.empty` or `bufferization.alloc_tensor`.

`startEmit` initializes sparse insertion state, sorts dependent loop lists for slice-driven codegen, collects operands, and initializes `LoopEmitter` with tensor values, output flags, loop count, dependent-level callback, and emit strategy. `genLoopBoundary` packages active reduction, expansion, and insertion-chain values into loop-carried parameters, invokes a callback to enter or exit loop boundaries, and writes updated values back to environment state.

Reduction and expansion methods keep `Merger` expression values synchronized with current SSA values so recursive expression generation can reuse hoisted or scalarized values.

## Dependencies
The file includes `CodegenEnv.h`, bufferization IR, linalg utilities, sparse tensor type helpers, tensor IR, and optional support. It depends on `Merger` for expression/lattice state and `LoopEmitter` for loop IVs and loop-carried SSA management.

## Integration Points
`Sparsification.cpp` constructs and mutates `CodegenEnv` throughout the rewrite. `CodegenEnv` bridges high-level expression analysis to low-level loop emission and enforces consistency between linalg operands, merger tensor ids, and loop emitter tensor ids. It also tracks sparse output insertion chains consumed by final result generation.

## Risks
Many invariants are enforced with asserts: single start of emission, valid sparse output state, live expansion state, reduction nesting, and custom reduction identity access. `outerParNest` controls when expansion is used and must match loop scheduling assumptions. The admissibility logic relies on previous scheduling rejecting impossible sparse output cases, so pipeline ordering matters.

## Test/build signals
Build signals are compilation with `CodegenEnv.h` and sparse transform users. Tests should cover inadmissible negate-on-output reductions, simply dynamic sparse output updates, truly dynamic insertion from `tensor.empty`/`alloc_tensor`, reduction scalarization, expansion at the correct loop depth, and both functional and sparse-iterator emit strategies.
