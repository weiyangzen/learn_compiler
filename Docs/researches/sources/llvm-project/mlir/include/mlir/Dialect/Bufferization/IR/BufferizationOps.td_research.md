# Research: sources/llvm-project/mlir/include/mlir/Dialect/Bufferization/IR/BufferizationOps.td

## Purpose
Defines Bufferization dialect operations that bridge tensors and buffers and express allocation/deallocation semantics.

## Important APIs/Data Structures
Important ops include `bufferization.alloc_tensor`, `clone`, `materialize_in_destination`, `dealloc_tensor`, `to_tensor`, `to_buffer`, and `dealloc`, plus traits and constraints for tensor/buffer type matching.

## Control Flow
Tensor IR is gradually rewritten using boundary ops such as `to_tensor` and `to_buffer`, temporary tensor allocations are represented by `alloc_tensor`, and later passes lower or eliminate these artifacts into memref allocations/deallocations.

## Dependencies
It includes allocation, view-flow, bufferizable, and type interfaces plus destination-style, infer-type, side-effect, and subset interfaces.

## Integration Points
Generated operation classes are included by `Bufferization.h` and consumed by one-shot bufferization, deallocation, canonicalization, transform ops, and dialect conversion passes.

## Risks
Boundary ops encode ownership and aliasing assumptions; incorrect traits or side effects can let canonicalization remove required copies. `dealloc` condition/retain semantics are especially sensitive for ownership-based deallocation.

## Test/Build Signals
Generated op includes, dialect docs, verifier/canonicalization tests for each op, and end-to-end bufferization/deallocation tests validate it.
