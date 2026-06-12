# Research: sources/llvm-project/mlir/include/mlir/Dialect/Linalg/Transforms/Hoisting.h

## Purpose
This header declares Linalg/vector hoisting transformations for redundant vector transfers and vector broadcasts around loops.

## Important APIs/Data Structures
The public APIs are `hoistRedundantVectorTransfers(Operation *root, bool verifyNonZeroTrip = false)` and `hoistRedundantVectorBroadcasts(RewriterBase &rewriter, Operation *root)`. The header forward-declares `Operation`, `RewriterBase`, and `scf::ForOp`.

## Control Flow
`hoistRedundantVectorTransfers` scans under a root operation and iteratively hoists matching `vector.transfer_read`/`vector.transfer_write` buffer pairs out of immediately enclosing `scf.for` loops when aliasing and invariance conditions are satisfied. `hoistRedundantVectorBroadcasts` similarly hoists `vector.extract`/`vector.broadcast` patterns tied to loop iter_args and yielded broadcasts.

## Dependencies
The declarations depend conceptually on SCF loops, vector operations, alias/invariance checks, and rewriting utilities. The implementation will need the concrete dialect and analysis headers.

## Integration Points
These functions are invoked by corresponding transform ops in `LinalgTransformOps.td`: `structured.hoist_redundant_vector_transfers` and `structured.hoist_redundant_vector_broadcasts`. They are also relevant after vectorization and loop-invariant-code-motion opportunities.

## Risks
The transfer hoisting documentation warns that it does not model parallelism and is generally incorrect on distributed loops with memref semantics. Alias analysis limitations are a central risk, especially around view-like sources. `verifyNonZeroTrip` improves stability but does not fully solve distributed-loop correctness.

## Test/Build Signals
Build verifies users can link against the declarations. Tests should cover positive hoisting, non-hoisting when operands are loop-variant or aliasing is unsafe, zero-trip loop behavior with `verifyNonZeroTrip`, and distributed-loop cases where the transform must be avoided.
