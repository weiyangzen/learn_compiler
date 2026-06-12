# Research: sources/yasm/frontends/yasm/yasm-plugin.h

## Purpose
This header declares the frontend dynamic plugin loading interface used by shared-library CMake builds.

## Important APIs/Data Structures
It declares `int load_plugin(const char *name)` and `void unload_plugins(void)`. There are no public structs; plugin handles are private to `yasm-plugin.c`.

## Control Flow
The header has no runtime control flow. It documents that `load_plugin` returns `0` on failure and that `unload_plugins` releases loaded modules.

## Dependencies
The header is standalone aside from C function declaration syntax and include guards.

## Integration Points
Conditional includes in `yasm.c`, `tasm.c`, and `vsyasm.c` use this header only when `CMAKE_BUILD` and `BUILD_SHARED_LIBS` are defined. It is part of the shared-build alternative to statically linked `yasmstd`.

## Risks
The API does not expose error details, loaded module identity, or duplicate handling. Callers can only warn or fail based on a boolean result.

## Test/Build Signals
Compilation in shared CMake builds validates visibility. Runtime checks are plugin load success for `yasmstd` and clean shutdown through `unload_plugins`.
