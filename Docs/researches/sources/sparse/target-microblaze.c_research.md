# Research: sources/sparse/target-microblaze.c

## Purpose
`target-microblaze.c` defines the MicroBlaze target descriptor, fast integer ctype overrides, and endian macros.

## Important APIs/Data Structures
It exports `target_microblaze`. `init_microblaze()` sets fast16 and fast32 ctypes to int/unsigned int. `predefine_microblaze()` defines generic MicroBlaze macros plus big- or little-endian macros.

## Control Flow
Target initialization calls `init_microblaze()` and preprocessing calls `predefine_microblaze()`.

## Dependencies
It depends on `symbol.h`, `target.h`, and `machine.h`.

## Integration Points
The descriptor configures LP32, defaults to big-endian, and uses 64-bit long double.

## Risks
Endian-sensitive headers depend on `arch_big_endian` being configured before predefines. The descriptor has no builtin or ABI variant handling.

## Test/Build Signals
Signals include generic and endian-specific MicroBlaze macros and expected LP32/long-double settings.
