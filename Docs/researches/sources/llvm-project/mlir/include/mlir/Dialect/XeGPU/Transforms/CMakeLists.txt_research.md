# Research: sources/llvm-project/mlir/include/mlir/Dialect/XeGPU/Transforms/CMakeLists.txt

## Purpose

This CMake file generates XeGPU pass declaration, C API, and documentation includes from `Passes.td`.

## Important APIs and Data Structures

It sets `LLVM_TARGET_DEFINITIONS` to `Passes.td`, emits `Passes.h.inc` with `-gen-pass-decls -name XeGPU`, emits C API header and implementation includes with prefix `XeGPU`, declares the `MLIRXeGPUPassIncGen` dialect tablegen target, and generates pass documentation through `add_mlir_doc`.

## Control Flow

CMake invokes MLIR TableGen during the build. `Passes.h` includes the generated pass declarations and registration code, while C API sources use the generated C API includes.

## Dependencies

It depends on MLIR TableGen CMake macros and the local `Passes.td` file.

## Integration Points

This file links TableGen pass definitions to C++ pass factories, registration, command-line pass availability, C API pass registration, and generated documentation.

## Risks

If the pass names or generated target names diverge from includes in `Passes.h` or C API sources, downstream builds fail. Missing dependent dialect declarations in `Passes.td` can compile but fail when passes run.

## Test/Build Signals

Signals include successful generation of `Passes.h.inc`, `Passes.capi.h.inc`, and `Passes.capi.cpp.inc`; successful compilation of pass registration users; and pass documentation generation.
