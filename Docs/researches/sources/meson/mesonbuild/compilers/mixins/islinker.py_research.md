# Research: sources/meson/mesonbuild/compilers/mixins/islinker.py

## Purpose

This file defines a baseline mixin for compilers that also act as their own linker. It supplies no-op or unsupported linker methods so compiler classes such as Java or D-like tools can satisfy Meson's linker-facing interface without a separate linker object.

## Important APIs/Data Structures

`BasicLinkerIsCompilerMixin` implements methods such as `get_linker_exelist()`, `get_linker_output_args()`, `get_linker_always_args()`, `get_option_link_args()`, `get_std_shared_lib_link_args()`, `thread_link_flags()`, and many feature methods for LTO, sanitizers, RPATH, soname, link-whole, PIE, bitcode, and undefined symbols.

## Control Flow

Most methods return empty lists, `None`, `(False, False)`, or `( [], set() )`. Features that would be unsafe to silently ignore, such as `link_whole`, allow-undefined, PIE, bitcode bundles, and soname arguments, raise `EnvironmentException` or `MesonException`.

## Dependencies

The module imports typing and `EnvironmentException`, `MesonException`, and `is_windows` from `mesonlib`. Type-only imports reference `Compiler`, `BuildTarget`, and `OptionStore`.

## Integration Points

Compiler classes that do not need or cannot use a separate linker inherit this mixin. `JavaCompiler` in `java.py` is one direct user. Backend and target-generation code can call linker-like methods on the compiler and receive safe defaults.

## Risks

Silent empty returns are correct only for toolchains whose linker features are genuinely unsupported or irrelevant. A compiler needing real shared library, RPATH, LTO, or sanitizer linking must override these methods or use a richer linker integration.

## Test/Build Signals

Signals include no static linker requirement for users such as Java, response-file acceptance on Windows only, `get_linker_exelist()` returning the compiler executable, and explicit exceptions when unsupported linker features are requested.
