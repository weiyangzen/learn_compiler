# Research: sources/sparse/target-m68k.c

## Purpose
`target-m68k.c` defines the Motorola 68k target descriptor and preprocessor macro behavior.

## Important APIs/Data Structures
It exports `target_m68k`. `init_m68k()` sets fast16 and fast32 ctypes to int/unsigned int. `predefine_m68k()` emits `__m68k__`.

## Control Flow
The target setup path calls the init callback for ctype tuning and the predefine callback for preprocessing.

## Dependencies
It depends on `symbol.h`, `target.h`, and `machine.h`.

## Integration Points
The descriptor marks M68K as LP32, big-endian, signed-char, `wchar` as long, 96-bit long double, and max FP alignment 4.

## Risks
The descriptor does not model CPU variants or FPU variants. Long-double sizing and alignment must match the intended m68k ABI.

## Test/Build Signals
Signals include `__m68k__` output, big-endian configuration, long-double size, and fast integer ctype choices.
