# Research: sources/llvm-project/mlir/lib/Dialect/MemRef/IR/CMakeLists.txt

## Purpose

`IR/CMakeLists.txt` defines the `MLIRMemRefDialect` library target and lists the source files, generated dependencies, include metadata, and linked MLIR libraries required to build MemRef dialect IR support.

## Important APIs/data structures

- `add_mlir_dialect_library(MLIRMemRefDialect ...)` declares the dialect IR library.
- Source files are `MemRefDialect.cpp`, `MemoryAccessOpInterfaces.cpp`, `MemRefMemorySlot.cpp`, `MemRefOps.cpp`, and `ValueBoundsOpInterfaceImpl.cpp`.
- Generated dependencies are `MLIRMemRefOpsIncGen` and `MLIRMemoryAccessOpInterfacesIncGen`.
- Public linked libraries include Arith, control-flow interfaces, dialect utilities, infer interfaces, MemOp interfaces, memory-slot interfaces, shaped and side-effect interfaces, UB dialect, value bounds, and view-like interfaces.

## Control Flow

CMake configures this target by collecting the listed C++ sources, ensuring generated TableGen headers are available, and linking the target against the public libraries needed by MemRef operations and interfaces. Consumers of `MLIRMemRefDialect` inherit the public link dependencies.

## Dependencies

The file depends on generated MemRef op and memory-access interface headers and on numerous MLIR libraries: `MLIRArithDialect`, `MLIRArithUtils`, `MLIRControlFlowInterfaces`, `MLIRDialect`, `MLIRDialectUtils`, `MLIRInferIntRangeCommon`, `MLIRInferIntRangeInterface`, `MLIRInferStridedMetadataInterface`, `MLIRInferTypeOpInterface`, `MLIRIR`, `MLIRMemOpInterfaces`, `MLIRMemorySlotInterfaces`, `MLIRShapedOpInterfaces`, `MLIRSideEffectInterfaces`, `MLIRUBDialect`, `MLIRValueBoundsOpInterface`, and `MLIRViewLikeInterface`.

## Integration Points

This target is the build product consumed by passes, conversions, and tools that register or manipulate the MemRef dialect. `MemRefMemorySlot.cpp` brings Mem2Reg-related interfaces into the same library, while `MemRefDialect.cpp` initializes promised interfaces that are implemented in other libraries.

## Risks

The `ADDITIONAL_HEADER_DIRS` path contains `${PROJECT_SOURCE_DIR}/inlude/mlir/Dialect/MemRef/IR`, which appears to spell `include` as `inlude`; if this is not intentional or compensated elsewhere, it may reduce IDE/header metadata accuracy. Missing generated dependencies can cause parallel builds to race on TableGen outputs. Dropping public link libraries can compile locally but break downstream targets that rely on transitive interface definitions.

## Test/build signals

Build validation should compile `MLIRMemRefDialect` from a clean tree with parallelism enabled. Useful signals include generated `MemRefOps` and memory-access interface includes being present before compilation, successful linking of tools that register MemRef, and no unresolved symbols from memory-slot, UB, value-bounds, or side-effect interfaces.
