# Research: sources/llvm-project/mlir/examples/standalone/standalone-plugin/standalone-plugin.cpp

## Purpose
Implements MLIR dialect and pass plugin entry points for the standalone example.

## Important APIs/Data Structures
`mlirGetDialectPluginInfo` returning `DialectPluginLibraryInfo` and `mlirGetPassPluginInfo` returning `PassPluginLibraryInfo`.

## Control Flow
The dialect plugin callback inserts `StandaloneDialect` into a registry and registers standalone passes. The pass plugin callback registers standalone passes without dialect insertion.

## Dependencies
Depends on MLIR plugin headers, standalone dialect/pass headers, LLVM version/config macros, and weak symbol export attributes.

## Integration Points
Built as `StandalonePlugin` for dynamic loading into plugin-capable MLIR tools such as `mlir-opt`.

## Risks
Plugin API version and LLVM version must match the host tool. Weak exported symbol names are part of the plugin ABI.

## Test/Build Signals
A host tool can load the plugin and discover the standalone dialect and pass registration callbacks.
