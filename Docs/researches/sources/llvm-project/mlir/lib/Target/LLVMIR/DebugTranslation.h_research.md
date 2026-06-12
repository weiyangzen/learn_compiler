# Research: sources/llvm-project/mlir/lib/Target/LLVMIR/DebugTranslation.h

## Purpose
Declares the MLIR-to-LLVM debug translation helper and its caches.

## Important APIs/data structures
`DebugTranslation` constructor, public debug flag/location/expression/function translation methods, typed `translate` template, and private `translateImpl`/temporary recursive translation declarations.

## Control Flow
The header presents a stateful translator bound to one MLIR module operation and one LLVM module, carrying caches for locations, attributes, recursive IDs, distinct IDs, and files.

## Dependencies
Depends on MLIR LLVM dialect debug attributes, MLIR locations, LLVM `DIBuilder`, LLVM metadata types, and LLVM string/map utilities.

## Integration Points
Implemented by `DebugTranslation.cpp` and consumed by LLVMIR module export code.

## Risks
The translator is not a generic reusable singleton; cached metadata belongs to one LLVM module/context. The typed template relies on overload completeness and correct LLVM type inference.

## Test/build signals
Build verifies declaration/definition consistency. Export tests should observe stable metadata reuse for repeated attrs and locations.
