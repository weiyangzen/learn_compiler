# Research: sources/meson/mesonbuild/compilers/mixins/microchip.py

## Purpose

This file provides Microchip XC compiler mixins for XC16 and XC32. It captures cross-only constraints, XC16 flag behavior, XC32 GCC-derived feature limitations, standard-version thresholds, warning support based on embedded GCC version, and disabling of unsupported GNU-like features.

## Important APIs/Data Structures

`xc16_optimization_args` and `xc16_debug_args` map Meson levels. `Xc16Compiler` sets `id = 'xc16'` and implements XC16 command behavior. `Xc32Compiler` sets `id = 'xc32-gcc'`, stores `gcc_version`, and overrides GNU-like features to empty/unsupported forms. `Xc32CStds` and `Xc32CPPStds` inherit GNU standard mixins with XC32 version thresholds.

## Control Flow

XC16 construction rejects native use, enables assembly suffixes, and initializes empty warnings. XC16 argument conversion drops rpath/search-dir/`-L` and preserves `-D`/`-I`. XC32 construction also rejects native use, while methods disable instruction set, thread, OpenMP, PIC/PIE, profiling, sanitizers, custom linker selection, coverage, largefile, and prelink compile-arg append behavior.

## Dependencies

The module imports `os`, typing, GNU standard mixins, base `Compiler`, `EnvironmentException`, and `version_compare`. Type-only imports reference `BuildTarget` and `MachineInfo`.

## Integration Points

`detect.py` identifies Microchip output and chooses XC16 or XC32 compiler/linker classes. XC32 combines with GCC-like classes but overrides version constants and features to match Microchip's packaged GCC support.

## Risks

XC32 version and embedded GCC version are distinct; warning support uses `gcc_version`, while standard thresholds use XC32 version. Many inherited GNU-like features are intentionally disabled. XC16 debug flags are empty, and path normalization uses a long prefix slice that should be reviewed carefully before changes.

## Test/Build Signals

Signals include native-build rejection, expected no-op feature flags for XC32, correct XC32 C/C++ standard choices by XC32 version, warning support by `gcc_version`, XC16 `--nostdlib`, and removal of unsupported linker/search arguments.
