# Research: sources/sparse/target-s390.c

## Purpose
`target-s390.c` defines 31-bit s390 and 64-bit s390x target descriptors, predefines, type overrides, and asm constraint handling.

## Important APIs/Data Structures
It exports `target_s390` and `target_s390x`. `init_s390()` sets pointer ctypes and fast integer ctypes. `predefine_s390()` emits `__s390__`; `predefine_s390x()` emits `__zarch__`, `__s390x__`, then common s390 macro. `asm_constraint_s390()` marks `R`, `S`, and `T` constraints as memory operands.

## Control Flow
The s390 descriptor calls init and common predefine. The s390x descriptor calls its 64-bit predefine and uses the same asm constraint hook. Descriptors cross-link through target bitness pointers.

## Dependencies
It depends on `symbol.h`, `target.h`, `machine.h`, and `expression.h`.

## Integration Points
s390 is LP32, big-endian, unsigned-char, with `size_t_long`; s390x is LP64 with int128. Both set 64-bit long double and max FP alignment 8.

## Risks
The 31-bit s390 pointer-related ctype overrides are manual and ABI-sensitive. Only three memory asm constraints are handled.

## Test/Build Signals
Signals include macro output for s390 and s390x, target bitness switching, asm constraint memory marking, and pointer/size ctype checks.
