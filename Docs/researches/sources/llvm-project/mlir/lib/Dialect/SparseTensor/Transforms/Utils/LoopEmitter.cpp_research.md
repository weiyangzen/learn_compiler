# Research: sources/llvm-project/mlir/lib/Dialect/SparseTensor/Transforms/Utils/LoopEmitter.cpp

## Purpose
This file implements `LoopEmitter`, the stateful utility that emits SCF loops or sparse tensor iterator operations for sparse co-iteration. It prepares tensor level iterators, bufferizes tensor values, manages slice/index-reduction iterators, emits loop bodies, and exits loops while threading reductions and iterator state.

## Important APIs/data structures
Implemented methods include construction/initialization, `initializeLoopEmit`, `makeLevelIterator`, `initSubSectIterator`, `categorizeIterators`, loop-sequence enter/exit, `genAffine`, `emitForLoopOverTensorAtLvl`, `emitWhileLoopOverTensorsAtLvls`, `shouldIteratedByForLoop`, sparse-iterator co-iteration case setup, `enterCoIterationOverTensorsAtLvls`, `locateLvlAtAffineAddress`, `prepareLoopOverTensorAtLvl`, `exitForLoop`, `exitWhileLoop`, `exitCurrentLoop`, and free function `genCoIteration`.

Important data structures are `SparseTensorLevel`, `SparseIterator`, `LoopInfo`, tensor value buffers, level iterator stacks, dependent-level maps, slice metadata, reduced dependency counters, loop stack, loop sequence stack, and sparse iterator SSA values.

## Control Flow
Initialization records tensors, output flags, emit strategy, synthetic tensor rank, per-tensor level ranks, dependent level information, and storage for iterators. `initializeLoopEmit` bufferizes dense tensors with `bufferization.to_buffer`, obtains sparse values with `ToValuesOp`, creates synthetic dense levels when requested, constructs sparse tensor levels/iterators for manifest tensors, and initializes subsection iterators for affine index reduction.

Loop entry categorizes tensor levels into random-accessible and sparse iterators. Functional SCF mode emits a `scf.for`/`scf.parallel` when possible, otherwise emits a `scf.while` co-iteration over sparse iterators with an optional universal index. Sparse-iterator mode emits `sparse_tensor.extract_iteration_space`, `sparse_tensor.iterate`, or `sparse_tensor.coiterate`. Loop exit emits yields, forwards sparse iterators, updates loop-carried reductions, updates universal sequence indices, and locates dense iterators after while-loop exit.

## Dependencies
The file depends on `LoopEmitter.h`, `CodegenUtils.h`, arith, bufferization, linalg utilities, memref, SCF, SparseTensor IR/type helpers, and tensor IR. It uses `SparseTensorIterator` factory functions for simple, padded, sliced, subsection, synthetic, and co-iteration iterators.

## Integration Points
`Sparsification.cpp` calls `LoopEmitter` through `CodegenEnv` to emit sparse linalg loops. Other sparse lowering paths may call `genCoIteration` directly. The emitter produces SCF or sparse tensor iterator dialect operations that downstream passes lower further.

## Risks
This file has dense state-machine invariants: loop stack and loop sequence stack must stay aligned, iterator scopes must be linked in the correct order, and loop-carried reduction values must be updated in place. Parallel reductions assume a single simple binary reduction expression and commutativity is left to the caller. Sparse iterator mode is still partly transitional, with TODOs around co-iteration yield handling and cleanup. Slice-driven index reduction has specialized subsection iterator setup and currently limited dynamic slice support.

## Test/build signals
Tests should cover dense-only loops, single sparse for-loops, multi-sparse while co-iteration, universal index loops, sparse iterator emit strategy, sparse co-iterate cases, padded sparse tensors, slice encodings, affine index-reduction subsection iterators, parallel reduction emission, and dominance after while-loop exits. Assertion builds are important for stack and iterator invariants.
