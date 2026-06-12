# Research: sources/llvm-project/mlir/include/mlir/Tools/Plugins/PassPlugin.h

## Purpose

`PassPlugin.h` defines the public ABI for dynamically loaded MLIR pass plugins.

## Important APIs and Data Structures

- `MLIR_PLUGIN_API_VERSION` currently identifies plugin ABI version `1`.
- `PassPluginLibraryInfo` stores API version, plugin name/version, and `registerPassRegistryCallbacks`.
- `PassPlugin::load` loads and validates a dynamic library plugin.
- Accessors expose filename, plugin name, plugin version, and API version.
- `mlirGetPassPluginInfo()` is the weak C entry point implemented by plugins.

## Control Flow

Tool code loads a shared library, queries the C entry point, validates API compatibility, stores the library handle, and invokes the pass registry callback so new passes/pipelines become available to command-line parsing.

## Dependencies

The header depends on MLIR support aliases, LLVM `StringRef`, compiler attributes, dynamic library loading, `Error`, standard integers, and strings.

## Integration Points

Tool drivers such as `mlir-opt` can use this API to load external pass registrations at runtime. `DialectPlugin.h` reuses this API versioning model for dialect plugins.

## Risks

The struct is an ABI contract; additions/removals/reordering require version changes. The callback has global registration effects. Plugin lifetime is tied to the stored dynamic library handle, so wrappers must not be destroyed before registered code is safe to call.

## Test and Build Signals

Signals include plugin load tests, command-line pass availability after registration, version mismatch errors, and host tools successfully running a pass from a plugin.
