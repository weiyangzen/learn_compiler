# Research: sources/llvm-project/mlir/test/lib/Tools/PDLL/CMakeLists.txt

## Purpose
Builds generated PDLL patterns and the PDLL test pass library.

## Important APIs/Data Structures
Uses `add_mlir_pdll_library`, `add_mlir_library`, generated include dependency `MLIRTestPDLLPatternsIncGen`, `mlir_target_link_libraries`, and `target_include_directories`.

## Control Flow
First generates `TestPDLLPatterns.h.inc` from `TestPDLL.pdll`, then builds `MLIRTestPDLL` from `TestPDLL.cpp`, links required dialect/support libraries, and adds test dialect include paths.

## Dependencies
Depends on PDLL tooling, TestDialect includes, PDL/PDLInterp dialect libraries, cast interfaces, and transform utilities.

## Integration Points
Makes `test-pdll-pass` available to MLIR test binaries while excluding test code from libMLIR.

## Risks
Generated header dependency and include paths must match source/binary test dialect locations.

## Test/Build Signals
Successful generation of `MLIRTestPDLLPatternsIncGen` and linking of `MLIRTestPDLL`.

Source length: 39 lines.
