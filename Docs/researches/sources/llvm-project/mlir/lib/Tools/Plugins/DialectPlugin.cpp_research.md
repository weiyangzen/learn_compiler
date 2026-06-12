# Research: sources/llvm-project/mlir/lib/Tools/Plugins/DialectPlugin.cpp

## Purpose
This file implements `DialectPlugin::load`, the runtime loader for MLIR dialect plugins.

## Important APIs/data structures
The core API is `llvm::Expected<DialectPlugin> DialectPlugin::load(const std::string &filename)`. It returns a loaded `DialectPlugin` on success or an LLVM error on failure.

The plugin object stores the filename, the permanently loaded `llvm::sys::DynamicLibrary`, and `DialectPluginLibraryInfo` returned by the plugin entry point. The expected C ABI symbol is `mlirGetDialectPluginInfo`, and the accepted ABI version is `MLIR_PLUGIN_API_VERSION`.

## Control Flow
The loader opens the shared library using `getPermanentLibrary`. It then resolves `mlirGetDialectPluginInfo`, calls it to populate plugin metadata, validates the API version, and checks that `registerDialectRegistryCallbacks` is non-null. Any failure creates a `llvm::StringError` describing the library, missing entry point, version mismatch, or missing callback.

## Dependencies
The file depends on `mlir/Tools/Plugins/DialectPlugin.h`, LLVM dynamic-library support, LLVM `Expected`/error handling, and raw stream/Twine formatting utilities.

## Integration Points
`MlirOptMain.cpp` uses this loader for the `--load-dialect-plugin` command-line option, then invokes `registerDialectRegistryCallbacks(registry)`. Tools that expose dialect plugin loading should use the same path to enforce the standard MLIR plugin ABI.

## Risks
The loader assumes a plugin exports the exact symbol name and ABI version. A plugin built against a different MLIR revision will be rejected. The library is loaded permanently, so unload behavior is intentionally unavailable. A plugin with a valid callback can still mutate the registry in tool-specific ways, so caller-side ordering matters.

## Test/build signals
Build signals include successful compilation of `MLIRPluginsLib` and tools using it. Runtime tests should cover successful dialect plugin load, missing library, missing `mlirGetDialectPluginInfo`, wrong API version, and null registration callback diagnostics.
