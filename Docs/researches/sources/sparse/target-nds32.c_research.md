# Research: sources/sparse/target-nds32.c

## Purpose
`target-nds32.c` defines the Andes NDS32 target descriptor, type overrides, and endian predefines.

## Important APIs/Data Structures
It exports `target_nds32`. `init_nds32()` sets fast16/fast32 ctypes and `wchar` to unsigned int. `predefine_nds32()` emits `__NDS32__`, `__nds32__`, and weak endian macro `__NDS32_EB__` or `__NDS32_EL__`.

## Control Flow
The descriptor init callback adjusts ctypes, and the predefine callback emits target macros based on `arch_big_endian`.

## Dependencies
It depends on `symbol.h`, `target.h`, and `machine.h`.

## Integration Points
The descriptor configures LP32, little-endian default, and 64-bit long double.

## Risks
Endian predefine is weak, allowing other definitions to override it. There is no builtin list or subtarget feature modeling.

## Test/Build Signals
Signals include NDS32 macro emission, weak endian macro selection, and `wchar`/fast integer ctype settings.
