# Research: sources/meson/mesonbuild/compilers/mixins/arm.py

## Purpose

This file implements mixins for ARM Ltd `armcc` and Keil `armclang` compiler families. It supplies cross-build validation, warning/default behavior, assembly suffix support, optimization/debug flags, dependency-generation syntax, PCH behavior, and path normalization.

## Important APIs/Data Structures

`arm_optimization_args` and `armclang_optimization_args` map Meson optimization levels to vendor flags. `ArmCompiler` sets `id = 'arm'` and implements ARM Compiler 5 style behavior. `ArmclangCompiler` sets `id = 'armclang'` and implements Clang-like Keil armclang behavior while enforcing an `ArmClangDynamicLinker`.

## Control Flow

Both constructors reject non-cross builds. `ArmclangCompiler.__init__()` also validates linker type and exact compiler/linker version match, then installs supported base options. Methods return vendor-specific compile-only, dependency, PCH, color, optimization, debug, and path-rewrite behavior.

## Dependencies

The module depends on `os`, `mesonlib`, `ArmClangDynamicLinker`, `OptionKey`, `clike_debug_args`, and `clang_color_args`. It expects concrete compiler classes to provide `is_cross`, `linker`, `version`, `base_options`, and `can_compile_suffixes`.

## Integration Points

`detect.py` creates concrete ARM C/C++ classes when version output indicates ARM or armclang compilers. These mixins shape generated compiler commands and ensure the selected linker is compatible before build rules are emitted.

## Risks

ARM toolchains are cross-only, so native misconfiguration fails at construction. Armclang requires the `armlink` dynamic linker and matching version, making detection sensitive to cross-file linker setup. PIC and thread/coverage support intentionally return empty lists, so callers must not assume Unix-like defaults.

## Test/Build Signals

Signals include constructor rejection of native use, dependency files generated with expected `--depend` or `-MD -MT -MF` syntax, `.s`/`.sx` source support, valid PCH suffix/use arguments, and correct optimization flag mapping for each Meson level.
