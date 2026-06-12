# Research: sources/llvm-project/mlir/include/mlir/Dialect/SparseTensor/Utils/Merger.h

## Purpose
This header declares the sparse tensor `Merger`, the utility responsible for building and manipulating iteration lattices used during sparsification of linalg tensor expressions. It encodes tensor expressions, loop/tensor/level relationships, and lattice sets that drive sparse coiteration code generation.

## Important APIs and Data Structures
Identifier aliases include `TensorId`, `LoopId`, `TensorLoopId`, `ExprId`, `LatPointId`, and `LatSetId`, plus helper pairs `LvlLTPair` and `LoopCoeffPair`.

`TensorExp` represents tensor index notation expressions. Its `Kind` enum covers tensor/invariant/loop/synthetic-zero leaves, many unary and binary arithmetic/math/cast/compare operations, semiring operations (`kUnary`, `kBinary`, `kReduce`, `kSelect`, `kBinaryBranch`), and dense-only operations. It stores child expression IDs, associated IR values, operations, and semantic attributes.

`LatPoint` stores a bitvector conjunction of tensor-loop conditions, a simplified bitvector, and the expression ID to evaluate under that condition.

`Merger` stores tensor/loop metadata and vectors of tensor expressions, lattice points, and lattice sets. Public methods allocate expressions and lattices, combine lattice sets conjunctively/disjunctively, map operations across sets, optimize/simplify conditions, query expression and tensor participation, configure loop-to-level mappings including dependent index reductions, iterate over tensor-loop IDs, build lattices from expression trees, build tensor expressions from `linalg::GenericOp`, and rebuild SSA values.

## Control Flow
Sparsification first constructs a `Merger` for the tensors and loops in a linalg operation. It records level types and loop-level mappings, builds a tensor expression DAG from linalg SSA, recursively builds iteration lattices for loop order, optimizes lattice conditions, then codegen walks lattice points to emit loops/conditions and reconstruct expression SSA.

## Dependencies
The header depends on Linalg IR, sparse tensor enums and generated IR, MLIR `Value`, and LLVM `BitVector`. It uses optional values and MLIR rewriting concepts through declarations such as `RewriterBase`, `Location`, and `linalg::GenericOp`.

## Integration Points
`Merger` is core to the sparsification pass. It consumes sparse tensor level type information, linalg indexing structure, sparse semiring ops from `SparseTensorOps.td`, and emits information used by loop/code generation. It also models dependent index expressions such as `A[i+j]`.

## Risks
The merger uses compact unsigned IDs and asserts heavily for validity; invalid IDs or stale references can cause debug assertions or subtle release-mode errors. The header warns against retaining references to internal vectors across insertions because `SmallVector` reallocation can invalidate them. Correctness depends on accurate level type registration and on simplifying conditions without dropping required sparse iteration constraints. Dense-only and semiring operations need careful expression-kind handling.

## Test and Build Signals
Useful tests include sparsification of linalg ops with unary, binary, reductions, custom semiring regions, sparse outputs, dense operands, dependent index expressions, and mixed dense/compressed/singleton levels. Debug builds can catch ID and bounds issues through assertions. Build signals come from compiling sparsification utilities and passes that include `Merger.h`.
