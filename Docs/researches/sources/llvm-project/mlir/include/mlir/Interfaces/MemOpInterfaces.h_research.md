# Research: sources/llvm-project/mlir/include/mlir/Interfaces/MemOpInterfaces.h

## Purpose
This header exposes generated declarations for memory operation interfaces and declares helper functions for memory-space cast verification and bubbling. It supports operations that perform or consume memory-space casts.

## Important APIs/Data Structures
Custom declarations are `detail::verifyMemorySpaceCastOpInterface(Operation *op)` and `detail::bubbleDownInPlaceMemorySpaceCastImpl(OpOperand &operand, ValueRange results)`. Generated declarations come from `mlir/Interfaces/MemOpInterfaces.h.inc`.

## Control Flow
Generated `MemorySpaceCastOpInterface` verification calls the detail verifier. Consumers can use the bubbling helper to rewrite an operand that references a promotable memory-space cast, returning either in-place success or replacement values.

## Dependencies
The header includes `mlir/IR/OpDefinition.h` and relies on generated interface code. It references `FailureOr`, `std::optional`, `SmallVector`, `Value`, `ValueRange`, and `OpOperand`.

## Integration Points
The `bubble-down-memory-space-casts` pass and dialect memory-space cast operations use this header. It bridges cast-like ops and consumers that can absorb or push casts through their semantics.

## Risks
The bubbling helper's return contract distinguishes in-place mutation from replacement values; callers must erase/replace the original op only when appropriate. Missing verifier implementation linkage can produce build failures.

## Test/Build Signals
Tests should cover valid and invalid memory-space cast ops, promotable source detection, in-place bubbling, replacement-value bubbling, and failure when an operand is not produced by a supported cast. Build success requires generated include availability and helper implementations.
