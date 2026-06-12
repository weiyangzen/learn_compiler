# Research: sources/llvm-project/mlir/examples/toy/Ch6/CMakeLists.txt

## Purpose
Builds the Chapter 6 Toy compiler target when MLIR execution engine support is enabled. It adds LLVM/JIT-oriented sources and link libraries on top of the Chapter 5-style Toy and affine infrastructure.

## Important APIs/data structures
Important commands are the `MLIR_ENABLE_EXECUTION_ENGINE` guard, `set(LLVM_LINK_COMPONENTS Core Support nativecodegen OrcJIT)`, TableGen generation of `ToyCombine.inc`, `add_toy_chapter(toyc-ch6 ...)`, generated target dependencies, and `target_link_libraries` entries for execution engine, LLVM dialect/conversion, memref, target export, and translations.

## Control flow
CMake returns early if the execution engine is unavailable. Otherwise it configures include generation, combines TableGen rewrites, declares `toyc-ch6` sources including `LowerToLLVM.cpp`, and links the expanded MLIR/LLVM libraries required for lowering and execution support.

## Dependencies
Depends on MLIR Toy build helpers, TableGen, Chapter 6 source files, generated Toy op/interface targets, LLVM native codegen/ORC JIT, and MLIR LLVM conversion/export libraries.

## Integration points
Produces `toyc-ch6`, which extends the Toy pipeline beyond affine lowering toward LLVM lowering and execution. The listed subset includes the build wiring and shared dialect/header pieces.

## Risks
Build availability depends on `MLIR_ENABLE_EXECUTION_ENGINE`. Link libraries must stay synchronized with `LowerToLLVM.cpp` and driver behavior even though those files are outside this work item. Early return can hide missing Ch6 target coverage in builds without execution support.

## Test/build signals
Signals include `toyc-ch6` target availability when execution engine is enabled, successful generated targets `ToyCh6OpsIncGen`, `ToyCh6ShapeInferenceInterfaceIncGen`, `ToyCh6CombineIncGen`, and link success against execution/LLVM translation libraries.
