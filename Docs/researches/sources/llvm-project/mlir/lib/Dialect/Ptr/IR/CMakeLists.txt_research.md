# Research: sources/llvm-project/mlir/lib/Dialect/Ptr/IR/CMakeLists.txt

## Purpose
This file defines the build targets for Ptr dialect IR support. It separates memory-space interface support from the main Ptr dialect library.

## Important APIs/data structures
The file uses `set(LLVM_OPTIONAL_SOURCES ...)` and two `add_mlir_dialect_library` invocations. Targets are `MLIRPtrMemorySpaceInterfaces` for `MemorySpaceInterfaces.cpp` and `MLIRPtrDialect` for `PtrAttrs.cpp`, `PtrTypes.cpp`, and `PtrDialect.cpp`.

## Control Flow
CMake first records optional sources, then creates the memory-space interface library with generated enum/interface dependencies. It then creates the main dialect library and links it against IR, data layout, memory slot, infer type, view-like, and the memory-space interface target.

## Dependencies
Generated dependencies include `MLIRPtrOpsEnumsGen`, `MLIRPtrMemorySpaceInterfacesIncGen`, `MLIRPtrOpsAttributesIncGen`, and `MLIRPtrOpsIncGen`. Link dependencies include `MLIRIR`, `MLIRDataLayoutInterfaces`, `MLIRMemorySlotInterfaces`, `MLIRInferTypeOpInterface`, `MLIRViewLikeInterface`, and `MLIRPtrMemorySpaceInterfaces`.

## Integration Points
The target split lets memory-space attributes/interfaces be consumed independently by the main dialect and any external users that only need interface definitions. `MLIRPtrDialect` is the integration target for operation, type, attribute, data-layout, and memory-effect behavior.

## Risks
Generated include dependencies must stay aligned with TableGen files; missing `DEPENDS` entries can cause parallel build races. Link dependencies must track interfaces used by `PtrDialect.cpp` and `PtrTypes.cpp`, especially data layout and memory-space interfaces.

## Test/build signals
Successful builds should produce both Ptr libraries and generated include files before compilation. Failures around missing `.inc` files, unresolved interface symbols, or missing data-layout methods indicate this CMake target graph is incomplete.
