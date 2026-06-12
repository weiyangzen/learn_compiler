# Research: sources/llvm-project/mlir/include/mlir/Dialect/Ptr/IR/MemorySpaceInterfaces.h

## Purpose
Public C++ header exposing generated memory-space attribute interfaces for the pointer dialect.

## Important APIs/Data Structures
Forward-declares `Operation`, `DataLayout`, and pointer dialect enums `AtomicBinOp` and `AtomicOrdering`. Includes generated `MemorySpaceAttrInterfaces.h.inc`.

## Control Flow
No runtime logic is present. The header sets up declarations needed by generated interface methods.

## Dependencies
Includes MLIR attribute, builtin attribute, and operation definition headers, plus `<functional>` and `<optional>` for interface method signatures.

## Integration Points
`PtrAttrs.h`, `PtrDialect.td`, and pointer operation verification use the generated `MemorySpaceAttrInterface` to query whether loads, stores, atomics, and casts are valid for a memory space.

## Risks
The forward-declared enums must match generated enum definitions. Interface signatures include diagnostics and data layout pointers, so include order and namespace correctness matter.

## Test/Build Signals
Compilation after generating `MemorySpaceAttrInterfaces.h.inc` is the main signal. Verifier tests for memory-space-specific load/store/atomic/cast legality exercise the interface.
