# Research: sources/sparse/target-openrisc.c

## Purpose
`target-openrisc.c` defines the OpenRISC target descriptor, type overrides, and weak architecture predefines.

## Important APIs/Data Structures
It exports `target_openrisc`. `init_openrisc()` sets fast16/fast32 ctypes and `wchar` to unsigned int. `predefine_openrisc()` emits weak `__OR1K__` and `__or1k__` macros.

## Control Flow
Target initialization calls `init_openrisc()` and preprocessing calls `predefine_openrisc()`.

## Dependencies
It depends on `symbol.h`, `target.h`, and `machine.h`.

## Integration Points
The descriptor is intended for LP32, big-endian, 64-bit long double OpenRISC configuration.

## Risks
The local descriptor sets `.mach = MACH_NDS32`, which appears inconsistent with the file and target name and is a significant target-selection/build correctness risk. The predefines are weak and can be overridden.

## Test/Build Signals
Signals include checking that OpenRISC target selection maps to the expected machine id, weak OR1K macros are emitted, and ctype overrides apply.
