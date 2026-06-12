# Research: sources/llvm-project/mlir/lib/Target/SMTLIB/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRExportSMTLIB` translation library, which builds SMT dialect export support into SMT-LIB text.

## Important APIs/data structures
- `add_mlir_translation_library(MLIRExportSMTLIB ...)` declares the translation library.
- `ExportSMTLIB.cpp` is the only source file in the target.
- LLVM `Core` is listed as the required link component.
- Public MLIR link libraries are `MLIRArithDialect`, `MLIRFuncDialect`, `MLIRIR`, `MLIRSMT`, `MLIRSupport`, and `MLIRTranslateLib`.

## Control Flow
At build configuration time, the SMT-LIB exporter source is compiled into a translation library and linked against the dialects and translation infrastructure needed by the registration function in `ExportSMTLIB.cpp`.

## Dependencies
The library depends on the SMT dialect for operations/types, arith and func dialects for supported container contexts, core MLIR IR/support libraries, and `MLIRTranslateLib` for `mlir-translate` registration.

## Integration Points
Tools that link `MLIRExportSMTLIB` can call `smt::registerExportSMTLIBTranslation()` and expose the `export-smtlib` translation. The CMake link list must match the dialects registered by the exporter.

## Risks
If `MLIRSMT` or `MLIRTranslateLib` is removed, the exporter or registration symbols will fail to resolve. If dialect support expands in `ExportSMTLIB.cpp`, this CMake target may need additional dialect libraries.

## Test/build signals
A successful build compiles `ExportSMTLIB.cpp` and links all visitor and translation-registration symbols. Runtime smoke tests should verify that `mlir-translate --export-smtlib` is available in a binary that links this target.
