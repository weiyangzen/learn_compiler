# Research: sources/yasm/modules/arch/CMakeLists.txt

## Purpose
CMake include list for architecture modules.

## Important APIs/Data Structures
Includes `arch/lc3b/CMakeLists.txt` and `arch/x86/CMakeLists.txt`.

## Control Flow
CMake executes each architecture submodule file to register module sources.

## Dependencies
Depends on the listed architecture CMake files.

## Integration Points
Integrates LC-3b and x86 architecture modules into `YASM_MODULES`.

## Risks
Risk is new architecture modules being missed unless added here.

## Test/Build Signals
Build signal is CMake discovering both architecture modules.
