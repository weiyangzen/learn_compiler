# Research: sources/llvm-project/mlir/lib/Tools/Plugins/PassPlugin.cpp

## Purpose
This file implements `PassPlugin::load`, the runtime loader for MLIR pass plugins.

## Important APIs/data structures
The exported API is `llvm::Expected<PassPlugin> PassPlugin::load(const std::string &filename)`. It returns a loaded plugin wrapper containing the filename, permanent dynamic library handle, and `PassPluginLibraryInfo`.

The expected plugin symbol is `mlirGetPassPluginInfo`. The loader validates `info.apiVersion` against `MLIR_PLUGIN_API_VERSION` and requires `info.registerPassRegistryCallbacks`.

## Control Flow
The function opens the requested library permanently. It resolves the pass-plugin entry point, invokes it, checks ABI version compatibility, and verifies that a pass registration callback was supplied. Each failure path returns a formatted LLVM error, while success returns the initialized `PassPlugin`.

## Dependencies
It depends on `mlir/Tools/Plugins/PassPlugin.h`, LLVM `DynamicLibrary`, `Expected`, `StringError`, and formatting support.

## Integration Points
`MlirOptMain.cpp` installs this loader as the callback for `--load-pass-plugin`. After a plugin loads, `registerPassRegistryCallbacks()` makes plugin passes visible to the global pass registry and pipeline parser.

## Risks
Pass plugin loading mutates process-wide pass registry state, so repeated loads, load order, and plugin side effects can matter. ABI checks protect against version mismatch but cannot validate semantic compatibility of registered passes. Permanent loading avoids dangling callbacks but prevents unloading.

## Test/build signals
Important signals are `MLIRPluginsLib` builds and `mlir-opt` plugin tests. Runtime coverage should include valid pass plugin registration, invalid paths, missing `mlirGetPassPluginInfo`, incompatible API versions, and empty registration callback handling.
