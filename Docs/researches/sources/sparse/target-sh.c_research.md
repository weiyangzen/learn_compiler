# Research: sources/sparse/target-sh.c

## Purpose
`target-sh.c` defines the SuperH target descriptor, type overrides, and weak target predefines.

## Important APIs/Data Structures
It exports `target_sh`. `init_sh()` sets 64-bit integer ctypes to long long, pointer ctypes to int/unsigned int, fast integer ctypes to int/unsigned int, and `wchar` to long. `predefine_sh()` emits weak `__SH4__` and `__sh__`.

## Control Flow
Target initialization calls `init_sh()` before type use, and preprocessing calls `predefine_sh()`.

## Dependencies
It depends on `symbol.h`, `target.h`, and `machine.h`.

## Integration Points
The descriptor configures LP32, little-endian default, and 64-bit long double for the central target system.

## Risks
The weak `__SH4__` macro may be too specific if other SH variants are intended. Manual pointer and 64-bit type overrides must match target ABI expectations.

## Test/Build Signals
Signals include weak SH macro output, LP32 sizing, `wchar` as long, and correct int64/uint64 ctype choices.
