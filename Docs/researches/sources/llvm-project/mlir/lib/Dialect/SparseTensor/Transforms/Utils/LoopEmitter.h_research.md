# Research: sources/llvm-project/mlir/lib/Dialect/SparseTensor/Transforms/Utils/LoopEmitter.h

## Purpose
This header declares `LoopEmitter`, the sparse tensor loop construction utility used by sparsification. It abstracts tensor-level iterator setup and emits nested loops for dense traversal, sparse traversal, sparse co-iteration, slice-driven affine indexing, and sparse-iterator dialect mode.

## Important APIs/data structures
The header defines `TensorLevel` as a compressed tensor id/level pair and callback types `OutputUpdater`, `SynTensorBoundSetter`, and `DependentLvlGetter`.

Public APIs include `initialize`, constructors, `initializeLoopEmit`, `genAffine`, loop sequence enter/exit, `locateLvlAtAffineAddress`, `enterCoIterationOverTensorsAtLvls`, `enterCurrentCoIterationCase`, `exitCurrentLoop`, loop IV queries, tensor id queries, tensor-level pack/unpack helpers, value-position and coordinate getters, value-buffer getter, and the loop attribute name. The free function `genCoIteration` emits an SCF while co-iteration loop.

Private structures include `LoopInfo`, iterator categorization, for/while emission helpers, exit helpers, subsection iterator helpers, tensor buffers, sparse levels, iterator stacks, dependent-level maps, slice metadata, reduced dependency counters, loop stacks, loop sequence stacks, and sparse iterator SSA values.

## Control Flow
Clients initialize the emitter with tensors and loop metadata, call `initializeLoopEmit` to prepare buffers and iterators, then enter loop sequences and nested co-iteration loops. At each loop level, clients can query IVs, coordinates, positions, and value buffers. Exiting a loop forwards iterator and reduction state and restores the builder insertion point after the loop.

## Dependencies
The header includes `SparseTensorIterator.h`, SparseTensor IR/enums, SparseTensor pass options, `Merger.h`, pattern matching, and STL vector support. It uses MLIR builders, locations, values, regions, and rewrite infrastructure.

## Integration Points
`CodegenEnv` wraps much of this API for `Sparsification.cpp`. The emitter is a central bridge between abstract merger lattices and concrete SCF/sparse-iterator IR. Loop attributes mark generated loops so later code can identify sparse-emitted constructs.

## Risks
The class is mutable and must be used in a strict enter/exit nesting order. `TensorLevel` compression depends on the current number of tensors, including the synthetic tensor. Sparse output and synthetic tensor handling are special cases, and misuse can produce invalid coordinates or buffer accesses. Sparse iterator mode and functional SCF mode share the same public API but have different available internal state.

## Test/build signals
Build signals include users compiling against the packed tensor-level API and iterator factories. Tests should indirectly verify this header through sparsification cases that exercise loop IV queries, tensor coordinate queries, output initialization callbacks, synthetic bounds, slice-dependent levels, co-iteration, and sparse iterator emission.
