# Research: sources/rust/src/tools/run-make-support/src/external_deps/c_build.rs

## Purpose
This module provides convenience helpers for building native C/C++ static and dynamic libraries used by run-make tests.

## Important APIs/Data Structures
Public APIs are `build_native_static_lib`, `build_native_static_lib_optimized`, `build_native_dynamic_lib`, and `build_native_static_lib_cxx`. They return `PathBuf` paths to generated artifacts.

## Control Flow
Static helpers compile C/C++ source files into object files with `cc`/`cxx`, then archive them with `llvm_ar`. Dynamic helper compiles an object and links it using MSVC, Darwin, Windows GNU, or generic shared-library flags. Output names come from `artifact_names`.

## Dependencies
It depends on C/C++ compiler wrappers, `llvm_ar`, target predicates, and `path_helpers::path`.

## Integration Points
Run-make tests call these helpers to create native libraries in the test working directory before invoking rustc/linkers.

## Risks
The source file naming convention is fixed to `<lib_name>.c` or `<lib_name>.cpp`. Platform-specific linker flags are minimal and may not fit unusual targets. The `optimzed` parameter spelling is internal but harmless.

## Test/Build Signals
Successful helpers leave object and library files in the working directory and return the artifact path. Failures panic through the command wrapper.
