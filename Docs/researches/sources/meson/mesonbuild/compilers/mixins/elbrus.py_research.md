# Research: sources/meson/mesonbuild/compilers/mixins/elbrus.py

## Purpose

This file implements the Elbrus `lcc` compiler mixin. It models an almost-GCC compiler while disabling unsupported features and adding custom search-dir/default-include discovery, standard option handling, prelinking, and OpenMP flags.

## Important APIs/Data Structures

`ElbrusCompiler` extends `GnuLikeCompiler` and sets `id = 'lcc'`. Important methods include `get_library_dirs()`, `get_program_dirs()`, `get_default_include_dirs()`, `get_optimization_args()`, `get_prelink_args()`, `get_pch_suffix()`, `get_option_std_args()`, and `openmp_flags()`.

## Control Flow

Construction calls the GNU-like initializer, then restricts `base_options` to supported features and initializes warning levels. Directory discovery runs the compiler with `--print-search-dirs`, parses `libraries:` or `programs:` lines without GCC's `=`, and filters/normalizes paths. Include discovery runs `-xc -E -v -` and extracts `--sys_include` lines from stderr.

## Dependencies

The file depends on `functools`, `os`, `subprocess`, `re`, `GnuLikeCompiler`, `gnu_optimization_args`, `Popen_safe`, and `OptionKey`. It has a type-only dependency on `BuildTarget`.

## Integration Points

`detect.py` selects Elbrus compiler classes when output/defines indicate `e2k` and `lcc`, then version extraction uses `__LCC__` defines. The mixin plugs into normal C/C++/Fortran command generation while providing Elbrus-specific search path and standard flag behavior.

## Risks

The parser assumes `lcc --print-search-dirs` formatting and stderr include markers. Unsupported GCC-like features are deliberately removed from `base_options`; re-adding them without toolchain support would break builds. `get_option_std_args()` reads options directly from coredata/target and must stay aligned with option key naming.

## Test/Build Signals

Signals include correct library/program/include path extraction, expected GNU optimization flags, `-r -nodefaultlibs -nostartfiles` prelink arguments, `-std=` standard flags when not `none`, and `-fopenmp` OpenMP support.
