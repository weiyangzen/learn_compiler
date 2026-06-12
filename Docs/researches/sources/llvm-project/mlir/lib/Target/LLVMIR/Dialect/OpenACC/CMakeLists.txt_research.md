# Research: sources/llvm-project/mlir/lib/Target/LLVMIR/Dialect/OpenACC/CMakeLists.txt

## Purpose

This CMake file declares the OpenACC-to-LLVM IR translation library. It builds the source file that lowers MLIR OpenACC dialect operations to LLVM IR runtime calls.

## Important APIs/data structures

The important build API is `add_mlir_translation_library`. It creates the `MLIROpenACCToLLVMIRTranslation` target from `OpenACCToLLVMIRTranslation.cpp`.

## Control Flow

CMake defines one translation library, links LLVM Core as an LLVM component, and publicly links the MLIR IR, LLVM dialect, OpenACC dialect, support, LLVM IR export support, and transform utilities libraries.

## Dependencies

The target depends on `MLIRIR`, `MLIRLLVMDialect`, `MLIROpenACCDialect`, `MLIRSupport`, `MLIRTargetLLVMIRExport`, and `MLIRTransformUtils`. These match the implementation's use of OpenACC ops, LLVM dialect functions, module translation, OpenMP/OpenACC builder support, and region/block ordering helpers.

## Integration Points

Downstream tools that export OpenACC dialect operations to LLVM IR must link this library so `registerOpenACCDialectTranslation` is available and the dialect interface can be registered. The dependency on LLVM IR export support connects it to generic `ModuleTranslation`.

## Risks

The implementation uses OpenMP/libomptarget runtime builder APIs, so link dependencies may need adjustment if those APIs move between MLIR/LLVM libraries. The CMake file does not list optional sources or generated dependencies because this directory has a single implementation source.

## Test/build signals

The direct build signal is successful compilation and linkage of `MLIROpenACCToLLVMIRTranslation`. Functional tests should link this target in an export tool and verify that OpenACC data operations lower to expected runtime calls.
