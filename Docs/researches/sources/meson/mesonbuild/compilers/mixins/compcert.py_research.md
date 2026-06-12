# Research: sources/meson/mesonbuild/compilers/mixins/compcert.py

## Purpose

This file provides the CompCert C compiler mixin. It defines CompCert-specific optimization/debug flags, unsupported feature defaults, assembly suffix handling, selected argument rewriting for the underlying GCC-like linker, and path normalization.

## Important APIs/Data Structures

`ccomp_optimization_args`, `ccomp_debug_args`, and `ccomp_args_to_wul` drive option mapping. `CompCertCompiler` sets `id = 'ccomp'` and implements compile/preprocess/output-related methods, warning levels, PIC/PCH/thread/coverage behavior, `_unix_args_to_native()`, and `compute_parameters_with_absolute_paths()`.

## Control Flow

Construction enables `.s` and `.sx` assembly sources and initializes empty warning levels. `_unix_args_to_native()` scans arguments and prefixes selected patterns such as `-ffreestanding` and `-r` with `-WUl,` so they are forwarded to the underlying linker. Include parameters are normalized relative to the build directory.

## Dependencies

The module imports `os`, `re`, and typing. Type-only imports reference `MachineInfo` and `Compiler`.

## Integration Points

Concrete CompCert C compiler classes combine this mixin with base compiler behavior after `detect.py` identifies `CompCert` output. Static and dynamic linker detection also has CompCert-specific linker branches.

## Risks

PIC is unsupported and PCH methods are placeholders. The forwarding list in `ccomp_args_to_wul` is intentionally limited, so additional linker arguments may need explicit handling. The path-normalization slice checks `i[:9] == '-I'`, which is unusual for a two-character prefix and should be treated cautiously if modified.

## Test/Build Signals

Signals include correct `-WUl,` forwarding for configured patterns, accepted assembly suffixes, expected optimization/debug flags, successful preprocess/compile-only commands, and absence of unsupported PIC/thread/coverage flags.
