# Research: sources/llvm-project/mlir/lib/Dialect/SPIRV/IR/SPIRVOpUtils.h

## Purpose
This header declares shared SPIR-V operation utility functions used by operation implementations and verifiers.

## Important APIs/data structures
The inline `getBitWidth(Type)` handles pointer, scalar integer/float, and vector integer/float types. It also declares `printVariableDecorations`, `extractValueFromConstOp`, and `verifyMemorySemantics`.

## Control Flow
`getBitWidth` dispatches by type kind: pointers currently return a fixed 64-bit width, scalar numeric types return their intrinsic bit width, and vectors return element count times element bit width. Unsupported types hit `llvm_unreachable`.

## Dependencies
It depends on `SPIRVOps.h` and MLIR/LLVM types reachable through that header.

## Integration Points
`SPIRVOps.cpp` defines the declared helpers and uses them for variable printing, constant integer extraction, and memory barrier semantics verification. Other SPIR-V IR implementation files can include this header to share the same semantics.

## Risks
Pointer width is hard-coded to 64 bits with a TODO warning; any caller that assumes target-specific pointer size may be wrong. `getBitWidth` assumes vectors contain integer or float elements and crashes on unsupported types rather than returning failure.

## Test/build signals
Build validates declaration/definition consistency with `SPIRVOps.cpp`. Unit or verifier tests should cover pointer, scalar, and vector bit-width consumers, plus memory semantics diagnostics through barrier ops.
