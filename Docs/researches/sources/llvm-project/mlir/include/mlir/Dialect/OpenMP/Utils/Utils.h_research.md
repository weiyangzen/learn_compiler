# Research: sources/llvm-project/mlir/include/mlir/Dialect/OpenMP/Utils/Utils.h

## Purpose
Declares utility predicates used by OpenMP transformations to determine when allocations require device shared memory.

## Important APIs/Data Structures
`allocaUsesRequireSharedMem(Value alloc)` checks whether uses of an allocation require shared memory for correctness. `opInSharedDeviceContext(Operation &op)` checks whether an operation is in a device context where shared memory may be required for allocations used across parallel threads.

## Control Flow
Only function declarations are present. The documented intended flow is a two-part decision: first identify whether an operation is in a relevant target/device context, then inspect allocation uses for parallel-region, reduction, private-clause, and call-use patterns.

## Dependencies
Includes `mlir/IR/Operation.h` and `mlir/IR/Value.h`. The functions live in namespace `mlir::omp`.

## Integration Points
The `StackToSharedPass` described in OpenMP pass definitions is the natural consumer. Other offload or lowering utilities can use these predicates before replacing stack allocations with OpenMP shared-memory allocation operations.

## Risks
The predicates encode target-device correctness boundaries. False negatives can produce inaccessible memory in device parallel regions; false positives can overuse shared memory and degrade performance. The comments include a duplicated “not not” wording but the intended condition is clear.

## Test/Build Signals
Compilation verifies declarations. Behavioral signals should include pass tests with allocas inside target regions, device functions, parallel regions, private operands, reductions, and function-call uses.
