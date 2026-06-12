# Research: sources/sparse/target-mips.c

## Purpose
`target-mips.c` defines MIPS32 and MIPS64 target descriptors and MIPS architecture predefines.

## Important APIs/Data Structures
It exports `target_mips32` and `target_mips64`. `predefine_mips()` emits generic MIPS macros, size macros such as `_MIPS_SZINT`, `_MIPS_SZLONG`, `_MIPS_SZPTR`, and endian macros. `predefine_mips64()` additionally emits `__mips64`.

## Control Flow
MIPS32 and MIPS64 descriptors call their predefine callbacks. Cross-links through `.target_64bit` and `.target_32bit` support switching bitness.

## Dependencies
It depends on `symbol.h`, `target.h`, and `machine.h`, using global ctypes and `arch_big_endian`.

## Integration Points
MIPS32 is LP32 with 64-bit long double and max FP alignment 8. MIPS64 is LP64 with int128 support. Both default big-endian and signed-char.

## Risks
Macro value `__mips` uses pointer bit size, which may or may not match expected ISA level semantics. ABI variants such as o32/n32/n64 are not explicitly modeled here.

## Test/Build Signals
Signals include size macro values under 32- and 64-bit targets, endian macro selection, `__mips64` for MIPS64, and target bitness switching.
