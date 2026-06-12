# Research: sources/llvm-project/mlir/lib/Target/LLVMIR/Transforms/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRTargetLLVMIRTransforms` dialect library that contains LLVM-target-aware helper passes for deriving MLIR data layout and target-feature attributes from LLVM target backends.

## Important APIs/data structures
- `add_mlir_dialect_library(MLIRTargetLLVMIRTransforms ...)` is the primary build declaration.
- Source members are `TargetToDataLayout.cpp`, `TargetToTargetFeatures.cpp`, and `TargetUtils.cpp`.
- `MLIRTargetLLVMIRTransformsIncGen` is listed as a tablegen-generated dependency for pass declarations.
- LLVM link components include target registry/backend pieces: `MC`, `Target`, `TargetParser`, and all target asm parsers, code generators, descriptions, and infos.
- Public MLIR link libraries include `MLIRDLTIDialect`, `MLIRLLVMDialect`, `MLIRPass`, and `MLIRTargetLLVMIRImport`.

## Control Flow
During configuration, CMake groups the three implementation files into one MLIR dialect library. The generated pass include target must be available before compilation. At link time, the library is connected to MLIR dialect/pass infrastructure and LLVM target components so its runtime helpers can initialize backends and construct `llvm::TargetMachine`/`llvm::DataLayout` objects.

## Dependencies
The build target depends on DLTI and LLVM dialect headers, MLIR pass infrastructure, LLVM target import support, and all configured LLVM target backends. The broad all-target link components are important because the transforms can optionally initialize and query arbitrary registered LLVM targets.

## Integration Points
This target is the build home for the `llvm-target-to-data-layout` and `llvm-target-to-target-features` style passes generated from `Passes.h.inc`. Downstream tools that link `MLIRTargetLLVMIRTransforms` get both pass implementations and the shared target utility functions.

## Risks
The all-target link components increase binary size and can expose configuration sensitivity if LLVM was built with a restricted target set. Removing `MLIRTargetLLVMIRTransformsIncGen` can break generated pass base class availability. Missing `MLIRTargetLLVMIRImport` would break use of import-side target/data-layout translation helpers.

## Test/build signals
A clean build should compile all three sources and resolve generated pass base classes from `Passes.h.inc`. Link failures around `llvm::TargetRegistry`, target initialization functions, DLTI/LLVM dialect symbols, or `translateDataLayout` indicate this file's dependency list is incomplete.
