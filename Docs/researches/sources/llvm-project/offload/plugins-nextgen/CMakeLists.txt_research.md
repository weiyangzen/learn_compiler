# Research: sources/llvm-project/offload/plugins-nextgen/CMakeLists.txt

## Purpose
This CMake file defines the common build setup for next-generation libomptarget plugins and dispatches into the selected plugin subdirectories. It establishes a shared `add_target_library()` function that plugin-specific CMake files use to create a static plugin target with common include paths, LLVM dependencies, debug macros, and plugin-common linkage.

## Important APIs and Data Structures
The central CMake API is:

- `function(add_target_library target_name lib_name)`: creates a static library target for a plugin and applies common compile, include, link, and target-property settings.

Important CMake variables:

- `common_dir` and `common_bin_dir`: source and binary include roots for plugin common code.
- `LLVM_LINK_LLVM_DYLIB`: selects either monolithic `LLVM` linkage or per-component LLVM library names.
- `llvm_libs`: computed LLVM dependency list.
- `OFFLOAD_PTHREAD_LIB`: pthread dependency used by plugin code.
- `LIBOMPTARGET_PLUGINS_TO_BUILD`: list of plugin subdirectories to include.
- `LIBOMPTARGET_SYSTEM_TARGETS` and `LIBOMPTARGET_TESTED_PLUGINS`: propagated back to the parent scope after plugin subdirectories run.

## Control Flow
The file first sets paths for common plugin code and adds the `common` subdirectory. It then defines `add_target_library()`.

Inside `add_target_library()`, CMake creates a static library, chooses LLVM linkage mode, updates compile flags through `llvm_update_compile_flags()`, adds common include directories, links `PluginCommon`, pthread support, and LLVM libraries, and defines `TARGET_NAME` plus `DEBUG_PREFIX` for the plugin. It also enables position-independent code on the target.

After the helper is defined, the file iterates `LIBOMPTARGET_PLUGINS_TO_BUILD`. For each plugin name, it verifies that a matching source directory exists. Unknown plugin names are treated as fatal configuration errors. Known plugins are added via `add_subdirectory(${plugin})`.

Finally, plugin-discovered system targets and tested plugin targets are copied to the parent CMake scope.

## Dependencies
This file depends on:

- The sibling `common` plugin directory.
- LLVM CMake helper functions such as `llvm_map_components_to_libnames()` and `llvm_update_compile_flags()`.
- A valid `PluginCommon` target created by the common subdirectory.
- Build variables supplied by the surrounding offload/LLVM build, including `LIBOMPTARGET_PLUGINS_TO_BUILD`, `OFFLOAD_PTHREAD_LIB`, and `LLVM_LINK_LLVM_DYLIB`.

The per-component LLVM list includes analysis, code generation, IR, linker, target, object, transform, support, and offloading-related components.

## Integration Points
Plugin-specific CMake files integrate by calling `add_target_library()`. The AMDGPU plugin file in this work item uses it to create `omptarget.rtl.amdgpu`.

The parent offload build integrates through `LIBOMPTARGET_SYSTEM_TARGETS` and `LIBOMPTARGET_TESTED_PLUGINS`, which report which target triples and plugin libraries should be considered available for testing.

The compile definitions `TARGET_NAME` and `DEBUG_PREFIX` are consumed by plugin source code and dynamic shim code for target naming and debug output.

## Risks
The helper always creates static libraries. If surrounding build assumptions change toward shared plugin targets, this function would be a central place requiring updates.

The fatal check for unknown plugin names is useful for configuration correctness but means spelling mistakes or stale cache values stop configuration early.

LLVM component linkage is broad. Missing a newly required component may only surface when a plugin starts using a new LLVM API and `LLVM_LINK_LLVM_DYLIB` is disabled.

Propagation of `LIBOMPTARGET_SYSTEM_TARGETS` and `LIBOMPTARGET_TESTED_PLUGINS` depends on plugin subdirectories mutating those variables before the final `PARENT_SCOPE` assignments.

## Test and Build Signals
Configuration should show all requested plugin directories being accepted or fail with `Unknown plugin target '<name>'`.

Build signals include successful creation of each plugin static target, availability of generated common include directories, successful linkage against `PluginCommon`, pthread, and LLVM libraries, and correct compile definitions for target-specific debug prefixes.

Testing signals come indirectly from plugin subdirectories adding entries to `LIBOMPTARGET_TESTED_PLUGINS` and target triples to `LIBOMPTARGET_SYSTEM_TARGETS`.
