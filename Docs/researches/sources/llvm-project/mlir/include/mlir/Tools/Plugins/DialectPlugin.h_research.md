# Research: sources/llvm-project/mlir/include/mlir/Tools/Plugins/DialectPlugin.h

## Purpose

`DialectPlugin.h` defines the public ABI for dynamically loaded MLIR dialect plugins.

## Important APIs and Data Structures

- `DialectPluginLibraryInfo` contains API version, plugin name/version, and `registerDialectRegistryCallbacks`.
- `DialectPlugin::load` loads a dynamic library and validates its entry point/version.
- Accessors expose filename, plugin name, plugin version, and API version.
- `registerDialectRegistryCallbacks` applies plugin registration to a `DialectRegistry`.
- `mlirGetDialectPluginInfo()` is the weak C entry point plugin authors implement.

## Control Flow

A tool loads a plugin file, fetches `mlirGetDialectPluginInfo`, checks the API version, stores the dynamic library handle, and later invokes the dialect registry callback to register dialects and extensions.

## Dependencies

The header depends on `DialectRegistry`, `PassPlugin.h` for the shared API version macro, LLVM `StringRef`, compiler attributes, dynamic library support, and `Error`.

## Integration Points

`mlir-opt`, `mlir-translate`, LSP servers, or custom tools can use this wrapper to extend dialect availability at runtime. Dialect plugins may also register passes because this header includes the pass plugin API.

## Risks

This is an ABI boundary: changing struct fields or callback ordering requires an API version bump. Plugins must keep string pointers valid. Loading untrusted dynamic libraries is code execution and should be controlled by the hosting tool.

## Test and Build Signals

Signals include dynamic plugin load tests, wrong-version rejection tests, missing-entry-point diagnostics, and end-to-end parsing of IR that requires a plugin-registered dialect.
