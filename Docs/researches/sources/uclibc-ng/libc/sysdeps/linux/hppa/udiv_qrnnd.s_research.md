# Research: sources/uclibc-ng/libc/sysdeps/linux/hppa/udiv_qrnnd.s

## Purpose
Provides hppa hand-written low-level arithmetic primitives used by multi-precision support routines in libc. The source is 286 lines / 6617 bytes and belongs to the HP PA-RISC Linux/uClibc-ng architecture port subset requested for group_007339.

## Important APIs/Data Structures
- Assembly/exported symbols: `__udiv_qrnnd`, `L$largedivisor`, `L$odd`, `L$FF..`.

## Control Flow
Callers pass limb pointers/counts in the architecture ABI. The assembly loops across words, propagates carry/borrow or shifted bits, writes result limbs, and returns the final carry, borrow, or quotient/remainder state.

## Dependencies
- Depends on the hppa Linux kernel ABI, uClibc-ng sysdeps include ordering, and the target assembler/compiler accepting the architecture-specific syntax..
- Assembly dependencies include register naming, syscall trap instruction encoding, ELF symbol visibility macros, and linker section placement..

## Integration Points
- Compiled into the architecture-specific libc object set and reached through standard libc symbols or internal low-level hooks.

## Risks
- Register save/restore mistakes, stack alignment errors, or wrong branch delay/return conventions can corrupt execution in ways that are hard to diagnose.
- Arithmetic carry/borrow edge cases and unaligned limb access are sensitive to word-size and endian assumptions.

## Test/Build Signals
- Build signal: compile or assemble this file as part of the uClibc-ng hppa sysdeps build with the target cross toolchain.
- Unit signal: compare limb arithmetic against a C reference implementation across carry, borrow, shift, zero-length, and maximal-word cases.
