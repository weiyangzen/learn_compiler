# Research: sources/llvm-project/mlir/examples/standalone/include/Standalone/CMakeLists.txt

## Purpose
Declares tablegen generation for the standalone dialect, operation/type definitions, documentation, and pass declarations.

## Important APIs/Data Structures
`add_mlir_dialect(StandaloneOps standalone)`, `add_mlir_doc`, `mlir_tablegen(StandalonePasses.h.inc --gen-pass-decls)`, and target `MLIRStandalonePassesIncGen`.

## Control Flow
It points `LLVM_TARGET_DEFINITIONS` at the dialect/pass `.td` files, generates op/type/dialect include fragments and documentation, and creates a public tablegen target for pass declarations.

## Dependencies
Depends on `AddMLIR.cmake`, MLIR tablegen, and the `.td` files in this directory.

## Integration Points
Generated `.inc` headers are included by standalone C++ headers and implementation files; generated docs integrate with MLIR doc targets.

## Risks
Changing `.td` names or dialect namespace must stay synchronized with include names such as `StandaloneOpsDialect.h.inc`.

## Test/Build Signals
Signals are generated `StandaloneOps*.inc`, `StandalonePasses.h.inc`, and documentation targets.
