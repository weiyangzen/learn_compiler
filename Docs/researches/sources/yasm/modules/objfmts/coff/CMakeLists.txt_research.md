# Research: sources/yasm/modules/objfmts/coff/CMakeLists.txt

## Purpose
Defines CMake build integration for the COFF, Win32, Win64, and x64 object-format modules.

## Important APIs/Data Structures
Uses `YASM_GENMACRO`, `SET`, `SET_SOURCE_FILES_PROPERTIES`, `YASM_ADD_MODULE`, and `list(APPEND YASM_MODULES ...)`.

## Control Flow
Generates `win64-nasm.c` and `win64-gas.c` from macro files, records them as dependencies of `coff-objfmt.c`, adds the module sources, and appends module aliases.

## Dependencies
Depends on macro source files, the `YASM_GENMACRO` helper, `coff-objfmt.c`, and `win64-except.c`.

## Integration Points
Used by CMake builds to ensure generated macro arrays exist before compiling the COFF object-format implementation.

## Risks
The module target is named `objfmt_coff` while `YASM_MODULES` appends `objfmt_win32`, `objfmt_win64`, and `objfmt_x64`; incorrect module registration would make formats unavailable despite successful compilation.

## Test/Build Signals
CMake configure/build should generate the macro C files and compile `objfmt_coff` without missing include errors.
