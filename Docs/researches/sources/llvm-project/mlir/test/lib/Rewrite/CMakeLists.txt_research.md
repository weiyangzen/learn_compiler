# Research: sources/llvm-project/mlir/test/lib/Rewrite/CMakeLists.txt

## Purpose
Builds the rewrite test library when PDL bytecode pattern support is enabled.

## Important APIs/Data Structures
Uses `MLIR_ENABLE_PDL_IN_PATTERNMATCH`, `add_mlir_library`, `EXCLUDE_FROM_LIBMLIR`, and `mlir_target_link_libraries`.

## Control Flow
CMake conditionally adds `MLIRTestRewrite` from `TestPDLByteCode.cpp`, marks it outside libMLIR, and links core IR/pass/support/transform utilities.

## Dependencies
Depends on MLIR CMake macros and libraries `MLIRIR`, `MLIRPass`, `MLIRSupport`, and `MLIRTransformUtils`.

## Integration Points
Controls whether `test-pdl-bytecode-pass` is available in test builds.

## Risks
If the feature flag is off, dependent PDL bytecode tests must be skipped or they will miss the pass.

## Test/Build Signals
Configuration-time presence of `MLIRTestRewrite` and successful linking provide build signals.

Source length: 17 lines.
