# Research: sources/llvm-project/mlir/lib/Target/IRDLToCpp/TranslationRegistration.cpp

## Purpose
Registers the `irdl-to-cpp` `mlir-translate` entry point.

## Important APIs/data structures
`registerIRDLToCppTranslation`, `TranslateFromMLIRRegistration`, and the callback that dispatches on `irdl::DialectOp` or `ModuleOp`.

## Control Flow
The registration callback translates a single dialect directly, or scans a module body for top-level `irdl::DialectOp` operations and translates each one. Other root operations emit an unsupported-operation diagnostic.

## Dependencies
Depends on the IRDL dialect, builtin module ops, the public IRDLToCpp translation API, and `mlir-translate` registration infrastructure.

## Integration Points
Makes `IRDLToCpp.cpp` reachable from the command-line translation driver and inserts `irdl::IRDLDialect` into the registry for parsing input.

## Risks
Module translation silently ignores non-IRDL top-level ops instead of rejecting mixed modules. Multiple dialects are emitted sequentially to the same output stream and rely on the generator for independent namespaces.

## Test/build signals
Command-line tests should invoke `irdl-to-cpp` on a single dialect, a module containing dialects, and unsupported roots. Build signal is linkage with the IRDLToCpp target library.
