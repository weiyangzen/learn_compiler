# Research: sources/uclibc-ng/libc/sysdeps/linux/microblaze/jmpbuf-unwind.h

## Purpose

This header teaches uClibc unwind/cancellation code how to decide whether a microblaze jump buffer unwinds past a given stack address or CFA.

## Important APIs and Data Structures

Macros: `_JMPBUF_UNWINDS`, `_JMPBUF_CFA_UNWINDS_ADJ`, `_JMPBUF_UNWINDS_ADJ.; typedefs: none declared; structs: none declared; function declarations: __attribute__`.

## Control Flow

There is no standalone runtime flow. Macros compare saved stack-pointer state from a `jmp_buf` against an address or unwinder CFA, with thread-native builds adding adjusted variants.

## Dependencies

It depends on `<setjmp.h>`, optional `<unwind.h>` and `<stdint.h>`, plus the architecture `__jmp_buf` slot that stores the stack pointer.

## Integration Points

It integrates setjmp/longjmp with pthread cancellation, cleanup handlers, and stack unwinding logic.

## Risks

The stack-growth direction and saved-SP slot must be correct. A wrong predicate can skip cleanup handlers or run handlers for frames that are still active.

## Test/Build Signals

Build signals are threaded and non-threaded builds including this header. Runtime signals are cancellation/cleanup tests that cross setjmp boundaries.
