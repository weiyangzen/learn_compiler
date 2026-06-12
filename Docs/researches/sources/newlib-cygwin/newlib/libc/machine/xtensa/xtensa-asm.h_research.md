# Research: sources/newlib-cygwin/newlib/libc/machine/xtensa/xtensa-asm.h

## Purpose
`xtensa-asm.h` provides shared assembly macros and byte-lane constants for Xtensa machine assembly routines in Newlib. It normalizes function entry/return and endian-sensitive shift and mask behavior across Xtensa ABI variants.

## Important APIs/data structures
The header defines assembly macros `leaf_entry`, `leaf_return`, `src_b`, and `ssa8`. `leaf_entry` emits `entry` only for windowed ABI builds and `leaf_return` emits `retw` or `ret` as appropriate. `src_b` and `ssa8` abstract endian-specific operand order or shift-address setup. It also defines `MASK0`, `MASK1`, `MASK2`, and `MASK3`, mapping byte positions in a 32-bit word to endian-appropriate bit masks.

## Control flow
The file has compile-time assembly selection. `XCHAL_HAVE_WINDOWED` and `__XTENSA_CALL0_ABI__` choose windowed versus call0 entry/return behavior. `__XTENSA_EB__` chooses operand order for shift helpers. `XCHAL_HAVE_BE` chooses big-endian or little-endian byte masks.

## Dependencies
It includes `<xtensa/config/core-isa.h>` for core feature macros and endian capability definitions. The macro syntax assumes the Xtensa assembler and is intended for `.S` files after preprocessing.

## Integration points
Xtensa assembly implementations such as `strcpy.S`, `strlen.S`, and `strncpy.S` include this file directly. The macro definitions are part of the local ABI contract for all leaf functions in the machine directory and are a single point of maintenance for endian byte detection.

## Risks
Changing these macros affects multiple low-level libc routines at once. A wrong ABI decision can corrupt returns or stack frames, while wrong byte masks can break string and memory routines only on one endian mode. Since the macros assume leaf functions that do not need extra stack spills, they are not safe for arbitrary non-leaf assembly code.

## Test/build signals
Build signals include successful preprocessing and assembly of all Xtensa machine `.S` files under call0 and windowed configurations. Behavioral signals come indirectly from passing string/memory tests on big- and little-endian Xtensa targets and from stack-unwind stability around leaf functions.
