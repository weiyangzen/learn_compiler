# Research: sources/yasm/modules/dbgfmts/null/CMakeLists.txt

## Purpose
This CMake fragment registers the null debug-format module with the CMake build.

## Important APIs/Data Structures
It uses `YASM_ADD_MODULE(dbgfmt_null ...)` with `dbgfmts/null/null-dbgfmt.c` as the implementation source.

## Control Flow
There is no runtime flow. CMake evaluates the macro, creates build rules for the module, and associates the module name with the source file.

## Dependencies
It depends on the top-level CMake environment defining `YASM_ADD_MODULE` and resolving source paths relative to the modules source layout.

## Integration Points
The fragment connects `null-dbgfmt.c` to module discovery in CMake builds. It is the CMake counterpart of `Makefile.inc`.

## Risks
If the module name differs from the exported C symbol convention in the implementation, module lookup can fail. If the source path drifts, CMake builds lose the null debug format even if Automake still works.

## Test/Build Signals
CMake configuration should include `dbgfmt_null`, and builds should compile `dbgfmts/null/null-dbgfmt.c` without additional sources.
