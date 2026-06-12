# Research: sources/newlib-cygwin/newlib/libc/machine/riscv/memcpy.c

## Purpose
Implements scalar speed-oriented RISC-V `memcpy` when size and vector assembly paths are not selected.

## Important APIs/Data Structures
Exports `memcpy` with `__inhibit_loop_to_libcall`. Internal helpers include `__libc_memcpy_bytewise` and, when misaligned access is not fast, `__libc_load_xlen` for safe unaligned source assembly.

## Control Flow
The function copies short ranges bytewise. For longer ranges it handles differing source/destination alignment by aligning destination and building word loads bytewise, otherwise aligns destination, copies unrolled XLEN words in groups of nine, and finishes with bytewise tail copy.

## Dependencies
Includes `../../string/local.h`, `xlenint.h`, `string.h`, and `sys/asm.h`; depends on `__riscv_misaligned_fast`, XLEN, vector, and optimization macros.

## Integration Points
Complements `memcpy-asm.S`, which owns size/vector configurations.

## Risks
Risks include reading beyond valid source in word paths, misaligned access assumptions, overlap misuse, and unrolled loop boundary errors.

## Test/Build Signals
Build the scalar speed path by disabling vector and size optimization. Tests should cover short copies, all alignments, large copies, and memory regions near page boundaries.
