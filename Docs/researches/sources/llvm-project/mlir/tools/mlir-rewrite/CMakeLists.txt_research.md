# Research: sources/llvm-project/mlir/tools/mlir-rewrite/CMakeLists.txt

## Purpose
This CMake file builds `mlir-rewrite`, a source-to-source MLIR rewrite driver with plugin support.

## Important APIs/data structures
- `LLVM_LINK_COMPONENTS` includes `Support`.
- `LIBS` includes affine analysis, IR/parser/pass/support/transform libraries, and all dialect registration.
- `include_directories(../../../clang/include)` adds Clang headers to the include path.
- `add_mlir_tool(... SUPPORT_PLUGINS)` enables plugin-capable executable creation.
- `export_executable_symbols_for_plugins` exports symbols for plugin use.

## Control flow
CMake sets link components and libraries, adds the Clang include directory, creates the tool target, links the MLIR libraries, updates compile flags, validates link libraries, and exports plugin symbols.

## Dependencies
It depends on MLIR parser, rewrite/transform-related libraries, all dialect registration, LLVM support, and Clang include availability.

## Integration points
The file exposes `mlir-rewrite` as a plugin-capable tool that can parse MLIR source and apply registered source rewriters.

## Risks
Plugin support requires exported executable symbols. Link-library omissions can surface only when specific rewriter code paths use parser or transform utilities.

## Test/build signals
Successful build creates `mlir-rewrite` and exports symbols needed by plugins. Link checks validate declared MLIR dependencies.
