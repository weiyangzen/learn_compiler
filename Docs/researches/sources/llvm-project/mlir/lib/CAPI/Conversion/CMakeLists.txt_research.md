# Research: sources/llvm-project/mlir/lib/CAPI/Conversion/CMakeLists.txt

## Purpose
This CMake file builds the global conversion-pass C API target `MLIRCAPIConversion` from `Passes.cpp`.

## Important APIs/data structures
It reads `MLIR_CONVERSION_LIBS` from a global CMake property, declares `MLIRCAPIConversion`, depends on `MLIRConversionPassIncGen`, and publicly links all conversion libraries collected in `${conversion_libs}`.

## Control Flow
At configure time it retrieves the conversion library list and creates one C API library. Runtime behavior is entirely in generated pass wrappers from `Passes.cpp`.

## Dependencies
Depends on the root CAPI wrapper function, the global `MLIR_CONVERSION_LIBS` property, and generated conversion pass C API include fragments from `MLIRConversionPassIncGen`.

## Integration Points
This target exposes conversion pass factories/registration to C API consumers and participates in the optional aggregate `MLIR-C` through the root wrapper.

## Risks
If `MLIR_CONVERSION_LIBS` is incomplete or the generated pass target is missing, C API conversion wrappers may compile but fail to link, or generated `.inc` includes may be absent.

## Test/build signals
Build should generate conversion pass C API fragments, compile `Passes.cpp`, and link against all conversion libraries. C API tests should instantiate representative conversion passes.

