# Research: sources/yasm/frontends/vsyasm/CMakeLists.txt

## Purpose
This CMake file defines the `vsyasm` executable, a Visual Studio oriented multi-file Yasm frontend. It generates the frontend license string source and selects static or shared-module link behavior.

## Important APIs/Data Structures
Key CMake commands are `INCLUDE_DIRECTORIES`, `ADD_CUSTOM_COMMAND`, `ADD_EXECUTABLE`, `TARGET_LINK_LIBRARIES`, `SET_SOURCE_FILES_PROPERTIES`, and `INSTALL`. The executable target is `vsyasm`; sources include `vsyasm.c` plus shared Yasm option parser sources.

## Control Flow
The file adds binary and Yasm frontend include paths, declares a Python command to generate `license.c` from `COPYING`, sets executable output to the build root, then branches on `BUILD_SHARED_LIBS`. Shared builds compile `vsyasm.c`, `yasm-options.c`, and `yasm-plugin.c`; static builds omit the plugin loader and link `yasmstd`.

## Dependencies
It depends on Python, `frontends/yasm/genstring.py`, `COPYING`, shared `frontends/yasm/yasm-options.c`, optional `yasm-plugin.c`, libyasm, `LIBDL`, and CMake parent variables.

## Integration Points
`vsyasm.c` includes `license.c` and reuses the regular Yasm option parser rather than the TASM parser. This build file also provides include paths so `frontends/yasm/...` headers resolve from the vsyasm source.

## Risks
Generated-file dependency correctness is essential because `license.c` is included, not compiled separately. Static/shared branch mismatches can produce missing plugin symbols or missing standard modules.

## Test/Build Signals
Signals include a generated `vsyasm` target, successful generation of `license.c`, and runtime checks such as `vsyasm --help`, `vsyasm -f win32 source.asm`, and multi-file output directory creation.
