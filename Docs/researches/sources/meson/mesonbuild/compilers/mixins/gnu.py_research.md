# Research: sources/meson/mesonbuild/compilers/mixins/gnu.py

## Purpose

This file implements GNU and GNU-like compiler mixins. It provides shared GCC-style command-line behavior, warning tables, optimization/debug/color flags, instruction-set flags, symbol visibility, default include/search-dir parsing, LTO/profile/sanitizer support, linker selection flags, and C/C++ standard option expansion.

## Important APIs/Data Structures

Important dictionaries include `clike_debug_args`, `gnu_optimization_args`, `gnulike_instruction_set_args`, `gnu_symbol_visibility_args`, `gnu_color_args`, `gnu_common_warning_args`, `gnu_c_warning_args`, `gnu_cpp_warning_args`, `gnu_objc_warning_args`, and `gnu_lang_map`. `gnulike_default_include_dirs()` caches default include path discovery. `GnuLikeCompiler` is the abstract base for GCC-style compilers, `GnuCompiler` represents actual GCC, and `GnuCStds`/`GnuCPPStds` expand language standards by version.

## Control Flow

`GnuLikeCompiler.__init__()` sets common base options according to platform and enables assembly suffixes. Search directories are obtained via `--print-search-dirs` through `_build_wrapper()`, then split and normalized. `GnuCompiler.__init__()` records defines and computes support booleans for color, pedantic, LTO auto, and LTO cache. Warning and standard methods add flags only when compiler versions meet thresholds.

## Dependencies

The module depends on `abc`, `functools`, `os`, `pathlib`, `re`, `subprocess`, Meson utilities/logging, `OptionKey`, `UserStdOption`, `CompileCheckMode`, and linker option style helpers. Type-only dependencies include `BuildTarget`, compiler base types, option dictionaries, and immutable list protocols.

## Integration Points

GNU-like C/C++/ObjC/Fortran compiler classes inherit this behavior directly or through Clang/Intel/Elbrus mixins. `detect.py` uses preprocessor defines and `gnu_lang_map` to identify GCC versions. Build option handling depends on `base_options`, standard option updates, and linker argument wrapping with `-Wl,` or `-Xlinker`.

## Risks

The warning tables and standard thresholds must track real GCC behavior. `--print-search-dirs` parsing differs across platforms and requires path separator repair on Windows-like outputs. LTO support is version-sensitive, especially auto jobs, incremental cache, and mold linker support. `has_arguments()` treats language-mismatch warnings as failure to avoid false positives.

## Test/Build Signals

Signals include parsed default include dirs, library/program dirs from search output, correct platform-dependent PIC/base options, warning expansion by version, standard choices by compiler version, successful `-fuse-ld=` generation for supported linkers, and LTO/profile/sanitizer flags matching requested options.
