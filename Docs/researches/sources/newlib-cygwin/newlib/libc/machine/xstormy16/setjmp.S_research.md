# Research: sources/newlib-cygwin/newlib/libc/machine/xstormy16/setjmp.S

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/xstormy16/setjmp.S` implements the xstormy16 `setjmp`/`longjmp` ABI support for saving and restoring nonlocal-control-flow state.

## Important APIs and Data Structures

- Primary public symbols or entry points: `setjmp`, `longjmp`.
- Assembly or exported labels detected: `longjmp`, `setjmp`.
- Allocator state is centered on `struct freelist_entry`, global `__malloc_end`, and global `__malloc_freelist` when `tiny-malloc.c` bodies are enabled.

## Control Flow

`setjmp` stores the ABI-required preserved registers, stack state, and return address into the caller-provided buffer and returns zero. `longjmp` restores that state, normalizes a zero status to one where the ABI requires it, and branches back through the saved return path. This xstormy16 variant saves/restores Stormy16 registers, stack pointer, and return address, forcing a zero longjmp status to return one.

## Dependencies

The file depends on newlib malloc/reentrancy declarations and Xstormy16 stack-pointer/heap-direction assumptions.

## Integration Points

The symbols satisfy the standard C nonlocal-jump API used by libc, compiler-generated code, and applications that include `<setjmp.h>`.

## Risks

A wrong saved-register set, stack-pointer slot, or return-value normalization will corrupt control flow after `longjmp`.

## Test and Build Signals

Source size signal: 57 lines. target build must assemble the file and nonlocal-jump tests should verify zero/nonzero returns and preserved callee-saved registers; allocator tests should exercise allocation, free/coalescing, realloc growth/shrink, calloc zeroing, alignment, valloc, and exhaustion near the stack gap.
