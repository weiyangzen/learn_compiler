# Research: sources/meson/mesonbuild/compilers/mixins/apple.py

## Purpose

This file provides Apple-specific compiler mixins for Xcode/Apple Clang behavior. It handles Homebrew `libomp` discovery for OpenMP, Apple compiler prelinking, and version thresholds for supported C and C++ standards.

## Important APIs/Data Structures

`_get_libomp_prefix()` caches `brew --prefix libomp`. `_get_homebrew_libomp_root()` chooses a detected or architecture-based fallback libomp root. `AppleCompilerMixin` implements `openmp_flags()`, `openmp_link_flags()`, and `get_prelink_args()`. `AppleCStdsMixin` and `AppleCPPStdsMixin` override version threshold constants used by standard-option mixins.

## Control Flow

OpenMP flag generation first tries dynamic Homebrew discovery for non-cross builds, then falls back to `/usr/local/opt/libomp` on x86-family systems or `/opt/homebrew/opt/libomp` otherwise. Link flags call `find_library('omp', [root/lib])` and raise `MesonException` if not found. Prelinking returns compiler-mediated `-nostdlib -r -o` arguments.

## Dependencies

The module depends on `functools`, `subprocess`, typing, and `MesonException`. It expects compiler instances to provide `info.cpu_family`, `is_cross`, and `find_library()`.

## Integration Points

Apple compiler classes compose this mixin with Clang/GNU-like compiler classes. The standard threshold constants are consumed by C/C++ standard option mixins. OpenMP integration depends on dependency detection using the returned compile and link flags.

## Risks

Homebrew detection is host-environment dependent and intentionally skipped for cross builds. Fallback paths may not exist on custom Homebrew prefixes. `openmp_link_flags()` fails hard if `libomp` cannot be found. The standard-version constants must track Apple Clang/Xcode versioning rather than upstream LLVM numbering.

## Test/Build Signals

Signals include cached successful `brew --prefix libomp`, compile flags containing `-Xpreprocessor -fopenmp` and the selected include directory, successful `find_library('omp')`, and correct exposure of newer C/C++ standards for Apple compiler versions.
