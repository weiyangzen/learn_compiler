# Research: sources/yasm/modules/CMakeLists.txt

## Purpose
Top-level CMake orchestration for Yasm standard modules and generation of static plugin initialization code.

## Important APIs/Data Structures
Important variables are `YASM_MODULES`, `YASM_MODULES_SRC`, `INIT_PLUGIN_C`, and `INIT_PLUGIN_C_REV`. Generated API surface is `yasm_init_plugin()` calling `yasm_register_module` for each module.

## Control Flow
Includes module category CMake files, compares an existing generated `init_plugin.c` against current module list/revision, regenerates when needed, emits extern declarations and registration calls, then builds `yasmstd` as a module or static library linked to `libyasm`.

## Dependencies
Depends on CMake, category CMake files under modules, `libyasm.h`, `libyasm/module.h`, and `YASM_ADD_MODULE` output.

## Integration Points
Integrates all standard module definitions into one loadable/static registration unit.

## Risks
Risk is regex parsing of module names, stale generated files if revision/list detection is wrong, and install destination differences for shared builds.

## Test/Build Signals
Build signal is CMake configure message about generating or reusing `init_plugin.c` and successful `yasmstd` target build.
