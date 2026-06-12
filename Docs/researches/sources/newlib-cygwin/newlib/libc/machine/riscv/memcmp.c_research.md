# Research: sources/newlib-cygwin/newlib/libc/machine/riscv/memcmp.c

## Purpose
Provides the C-side selection for RISC-V `memcmp`.

## Important APIs/Data Structures
Includes generic `../../string/memcmp.c` unless vector assembly is selected.

## Control Flow
Preprocessor dispatch chooses generic C or external assembly implementation.

## Dependencies
Depends on optimization and `__riscv_vector` feature macros.

## Integration Points
Pairs with `memcmp-asm.S` for vector fast path.

## Risks
Risk is duplicate/missing symbol under feature-macro combinations.

## Test/Build Signals
Build vector, non-vector, and size-optimized configurations; run equality and first-difference tests.
