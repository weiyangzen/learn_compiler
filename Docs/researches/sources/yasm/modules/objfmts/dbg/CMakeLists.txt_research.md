# Research: sources/yasm/modules/objfmts/dbg/CMakeLists.txt

## Purpose
This CMake fragment registers the debug object-format module with the Yasm build. The module is used to trace calls through the object-format interface rather than to produce a conventional object file.

## Important APIs/Data Structures
The only build API used here is `YASM_ADD_MODULE(objfmt_dbg objfmts/dbg/dbg-objfmt.c)`. It declares the module target and its source file. No C data structures are defined in this file.

## Control Flow
During CMake configuration, this fragment contributes one source file to the `objfmt_dbg` module. There is no runtime control flow; its effect is build-graph registration.

## Dependencies
The fragment depends on the surrounding Yasm CMake infrastructure defining `YASM_ADD_MODULE`. The listed source dependency is `objfmts/dbg/dbg-objfmt.c`.

## Integration Points
The debug object format becomes available to the module list through the top-level object-format build includes. Its runtime entry point is the `yasm_dbg_LTX_objfmt` module structure defined in `dbg-objfmt.c`.

## Risks
The file is intentionally minimal. The main risk is build drift: if `dbg-objfmt.c` is renamed, moved, or omitted from a non-CMake build file, CMake and Makefile-based builds can disagree about available modules.

## Test/Build Signals
A successful CMake configuration should include `objfmt_dbg` and compile `dbg-objfmt.c`. There are no tests named in this file.
