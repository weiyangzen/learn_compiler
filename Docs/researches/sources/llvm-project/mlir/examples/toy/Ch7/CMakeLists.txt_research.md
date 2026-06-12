# Research: sources/llvm-project/mlir/examples/toy/Ch7/CMakeLists.txt

## Purpose
Configures the chapter 7 Toy compiler build. It enables the chapter only when MLIR execution engine support exists, generates rewrite code, builds `toyc-ch7`, and links the MLIR libraries needed for parsing, optimization, lowering, LLVM translation, and JIT execution.

## Important APIs/Data Structures
Uses CMake macros/functions `add_subdirectory`, `mlir_tablegen`, `add_public_tablegen_target`, `add_toy_chapter`, `target_link_libraries`, and `include_directories`. Defines `LLVM_LINK_COMPONENTS` and the `ToyCh7CombineIncGen` generated target.

## Control Flow
The file returns early if `MLIR_ENABLE_EXECUTION_ENGINE` is false. Otherwise it adds headers, generates `ToyCombine.inc` from `mlir/ToyCombine.td`, declares `toyc-ch7` sources and generated dependencies, configures include paths for generated headers, and links required MLIR components.

## Dependencies
Depends on the Toy tutorial build infrastructure, MLIR TableGen, chapter 7 source files, generated op/interface targets from `include/toy/CMakeLists.txt`, and LLVM native codegen/ORC JIT components.

## Integration Points
Integrates all Ch7 parser, dialect, MLIR generation, lowering, shape inference, and combiner code into the `toyc-ch7` executable. It is also responsible for generated include visibility.

## Risks
The whole chapter is skipped without execution engine support. Missing generated targets or link libraries surface as build failures. Generated include paths must stay aligned with source includes such as `toy/Ops.h.inc`.

## Test/Build Signals
Primary signal is successful CMake generation and build of `toyc-ch7`. Functional signals are Toy chapter 7 tests running the executable through MLIR, LLVM, and JIT modes.
