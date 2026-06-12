# Research: sources/llvm-project/mlir/examples/toy/Ch5/CMakeLists.txt

## Purpose
Builds the Chapter 5 Toy compiler target, generated rewrite patterns, generated dialect/interface headers, and links the MLIR libraries needed for affine lowering and high-level optimization.

## Important APIs/data structures
Important CMake commands are `include_directories`, `add_subdirectory(include)`, `set(LLVM_TARGET_DEFINITIONS mlir/ToyCombine.td)`, `mlir_tablegen(ToyCombine.inc -gen-rewriters)`, `add_public_tablegen_target(ToyCh5CombineIncGen)`, `add_toy_chapter(toyc-ch5 ...)`, and `target_link_libraries`.

## Control flow
The file adds include paths, enters the `include` subtree to generate Toy ODS/interface code, generates `ToyCombine.inc`, declares the `toyc-ch5` source list, records TableGen dependencies, adds binary include directories, and links required MLIR components.

## Dependencies
Depends on the parent MLIR Toy build infrastructure providing `add_toy_chapter` and `mlir_tablegen`. Source dependencies include parser, MLIR generation, dialect, affine lowering, shape inference, and combine implementations.

## Integration points
Produces the `toyc-ch5` executable used by Chapter 5 tests and examples. Its generated targets feed `Dialect.cpp`, `ToyCombine.cpp`, and shape inference interface includes.

## Risks
Missing generated dependencies can cause parallel build races. Link libraries must remain aligned with headers used by `toyc.cpp` and `LowerToAffineLoops.cpp`, especially registered dialects/extensions and affine/memref/func support.

## Test/build signals
The main signal is successful build of `toyc-ch5` and generated targets `ToyCh5OpsIncGen`, `ToyCh5ShapeInferenceInterfaceIncGen`, and `ToyCh5CombineIncGen`. Runtime smoke tests should include `-emit=mlir-affine`.
