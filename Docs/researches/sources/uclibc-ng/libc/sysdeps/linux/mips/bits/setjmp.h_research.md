# Research: sources/uclibc-ng/libc/sysdeps/linux/mips/bits/setjmp.h

## Purpose

This header defines the mips machine `__jmp_buf` layout used by setjmp/longjmp assembly and C helpers.

## Important APIs and Data Structures

Macros: `_BITS_SETJMP_H`, `__ptr_size`.; typedefs: none declared; structs: none declared; function declarations: none declared

## Control Flow

There is no executable flow. The header exposes an array or struct layout whose slots correspond to registers saved in `setjmp` and restored by `longjmp`.

## Dependencies

It depends on the architecture ABI's callee-saved register set, stack pointer/link register conventions, and uClibc include ordering through `<setjmp.h>`.

## Integration Points

It integrates public jump-buffer types with architecture assembly files and unwind predicates such as `jmpbuf-unwind.h`.

## Risks

Any layout or alignment change must be synchronized with all save/restore assembly. ABI compatibility with existing binaries can also be affected.

## Test/Build Signals

Build signals are setjmp/longjmp compilation and size/alignment checks. Runtime signals are preservation of callee-saved registers and correct longjmp return values.
