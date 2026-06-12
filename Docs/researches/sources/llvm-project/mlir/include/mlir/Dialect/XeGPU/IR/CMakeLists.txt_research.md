# Research: sources/llvm-project/mlir/include/mlir/Dialect/XeGPU/IR/CMakeLists.txt

## Purpose
This CMake file declares TableGen generation for the XeGPU dialect, documentation, attributes, enums, attribute interfaces, and op interfaces.

## Important APIs/Data Structures
It calls `add_mlir_dialect(XeGPU xegpu)` and `add_mlir_doc`. It generates attribute definitions from `XeGPU.td` as `XeGPUAttrs.h.inc` and `.cpp.inc`, then generates enum declarations/definitions, attribute interface declarations/definitions, and op interface declarations/definitions from `XeGPUAttrs.td`.

## Control Flow
CMake alternates `LLVM_TARGET_DEFINITIONS` between `XeGPU.td` and `XeGPUAttrs.td` for different TableGen backends. Separate dialect TableGen targets are created for attrs, enums, attr interfaces, and op interfaces.

## Dependencies
The file depends on `XeGPU.td` and `XeGPUAttrs.td`, plus MLIR CMake macros. `XeGPU.td` includes the operation definitions transitively.

## Integration Points
Generated includes are consumed by `XeGPU.h`. Documentation output is generated for the `xegpu` dialect.

## Risks
The source selection looks unusual: attr definitions are generated with `LLVM_TARGET_DEFINITIONS XeGPU.td`, while enum/interface generation uses `XeGPUAttrs.td`. If includes change, target definitions must still expose the records required by each TableGen backend.

## Test/Build Signals
Build should emit XeGPU dialect/op/type includes, `XeGPUAttrs.*.inc`, `XeGPUEnums.*.inc`, `XeGPUAttrInterface.*.inc`, and `XeGPUOpInterface.*.inc`, plus dialect docs.
