# Research: sources/llvm-project/mlir/include/mlir/Target/IRDLToCpp/TranslationRegistration.h

## Purpose
Declares registration for the IRDL-to-C++ translation with MLIR translation infrastructure.

## Important APIs/Data Structures
`registerIRDLToCppTranslation()` is the sole public API. There are no local data structures beyond namespace placement.

## Control Flow
A tool calls this during startup; the implementation registers the translation command/handler so later CLI or programmatic dispatch can find it.

## Dependencies
Depends only on the `mlir` namespace declaration, keeping this header light.

## Integration Points
Integrated by tools that aggregate available translations, especially `mlir-translate`-style binaries.

## Risks
Forgetting to call this function leaves the translator unavailable even though the translation implementation may link.

## Test/Build Signals
Build signal is linkage with the registration implementation; functional signal is the translation appearing and accepting IRDL input in translation tests.
