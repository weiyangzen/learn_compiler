# Research: sources/sparse/target-ppc.c

## Purpose
`target-ppc.c` defines PowerPC 32-bit and 64-bit target descriptors, common PPC predefines, and an asm constraint hook.

## Important APIs/Data Structures
It exports `target_ppc32` and `target_ppc64`. `predefine_ppc()` emits common PowerPC macros and long-double-128 macros when applicable. `asm_constraint_ppc()` marks `Z` asm operands as memory. `init_ppc32()` sets fast integer ctypes.

## Control Flow
PPC32 calls its init and predefine callbacks; PPC64 emits 64-bit macros then calls the common predefine routine. The descriptors cross-link through `.target_64bit` and `.target_32bit`.

## Dependencies
It depends on `symbol.h`, `target.h`, `machine.h`, and `expression.h` for asm operand metadata.

## Integration Points
PPC32 is LP32, PPC64 is LP64 with int128. Both default big-endian and unsigned-char, and both expose `asm_constraint_ppc` to parser/evaluator asm handling.

## Risks
Only constraint `Z` is modeled here. Long-double predefines depend on global `ldouble_ctype.bit_size`, so ctype initialization order matters.

## Test/Build Signals
Signals include PPC macro sets for 32- and 64-bit targets, `_BIG_ENDIAN`, long-double-128 macros when configured, and asm constraint parsing for `Z`.
