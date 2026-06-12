# Research: sources/llvm-project/mlir/examples/toy/Ch2/CMakeLists.txt

## Purpose
Defines the build for the Ch2 Toy compiler target, introducing MLIR dialect and MLIR generation sources in addition to the front-end parser and AST dumper.

## Important APIs/Data Structures
- Calls `add_subdirectory(include)` to generate Toy dialect headers from TableGen.
- Sets `LLVM_LINK_COMPONENTS` to `Support`.
- Uses `add_toy_chapter(toyc-ch2 ...)` with `toyc.cpp`, `parser/AST.cpp`, `mlir/MLIRGen.cpp`, and `mlir/Dialect.cpp`.
- Adds dependency on `ToyCh2OpsIncGen`.
- Adds include directories for source headers and generated headers.
- Links MLIR libraries including analysis, function interfaces, IR, parser, side-effect interfaces, and transforms.

## Control Flow
CMake first descends into `include`, then declares the executable target and its generated-header dependency, then attaches include paths and link libraries.

## Dependencies
Depends on the repository's `add_toy_chapter` helper, LLVM Support, generated ODS output from `include/toy/CMakeLists.txt`, and MLIR libraries used by the driver/dialect/codegen sources.

## Integration Points
This file connects all Ch2 source files into the `toyc-ch2` binary. The generated include directory is required because `Dialect.h` includes `toy/Dialect.h.inc` and `toy/Ops.h.inc`.

## Risks
Removing `ToyCh2OpsIncGen` or generated include paths can create nondeterministic build failures when C++ compilation races TableGen generation. Link-library drift can surface as unresolved MLIR interface or parser symbols.

## Test/Build Signals
Primary signal is building `toyc-ch2`. Runtime smoke tests are `toyc-ch2 -emit=ast input.toy`, `toyc-ch2 -emit=mlir input.toy`, and parsing existing `.mlir` input through `-x mlir -emit=mlir`.
