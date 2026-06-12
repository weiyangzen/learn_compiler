# Research: sources/newlib-cygwin/Makefile.tpl

## Purpose
`Makefile.tpl` is the AutoGen template for the generated top-level `Makefile.in` used by the combined newlib/Cygwin/GCC-style source tree. It coordinates build, host, and target subdirectories, bootstrap stages, recursive configure/make calls, tool exports, runtime library paths, and stage comparison logic.

## Important APIs/data structures
The main data model is make variables populated by `configure` and `Makefile.def`: canonical triplets, `BUILD_SUBDIR`, `HOST_SUBDIR`, `TARGET_SUBDIR`, `SUBDIRS`, `TARGET_CONFIGDIRS`, `*_EXPORTS`, `*_FLAGS_TO_PASS`, `STAGE*_CFLAGS`, `STAGE*_TFLAGS`, `TARGET_LIB_PATH`, and `HOST_LIB_PATH`. AutoGen directives such as `[+ FOR bootstrap-stage +]` and `@if gcc-bootstrap` expand module-specific and bootstrap-specific rules.

## Control flow
The generated makefile starts with environment and tool definitions, builds exports for build/host/target contexts, includes target and host makefile fragments, defines library search paths, and then emits recursive rules for configured modules and bootstrap stages. Stage variables are layered so stage1 uses the installed compiler while later stages use previous-stage GCC drivers.

## Dependencies
It depends on `configure` substitutions, GNU make, AutoGen input from `Makefile.def`, shell utilities, compiler/binutils tool variables, and optional bootstrap fragments under `config/bootstrap-*.mk`.

## Integration points
This template is the central integration surface for top-level `configure`, module configure scripts, target libraries, GCC bootstrap, LTO plugin wrappers, and comparison helpers such as `contrib/compare-debug`.

## Risks
Small changes can alter every recursive build. RPATH manipulation, staged tool paths, and C++ target compiler propagation are fragile because they combine make expansion, shell expansion, and generated paths.

## Test/build signals
Useful signals are successful `configure`, generated `Makefile.in`, recursive `make all`, bootstrap stage completion, and `make compare` or compare-debug outputs. GNU make version checks fail early when the environment is too old.
