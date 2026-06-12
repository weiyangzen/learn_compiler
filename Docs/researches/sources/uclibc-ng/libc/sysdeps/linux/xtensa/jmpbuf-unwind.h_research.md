# Research: sources/uclibc-ng/libc/sysdeps/linux/xtensa/jmpbuf-unwind.h

## Purpose

Provides Xtensa-specific macros used by unwinding code to decide whether a saved jump buffer exits a stack frame.

## Important APIs/Data Structures

Defines `_JMPBUF_UNWINDS`, `_JMPBUF_CFA_UNWINDS_ADJ`, and `_JMPBUF_UNWINDS_ADJ` using `JB_SP`, `uintptr_t`, and `_Unwind_GetCFA`.

## Control Flow

At macro expansion time, the current frame address is compared with the saved stack pointer from the jmp buffer, accounting for downward-growing stacks.

## Dependencies

Depends on `<setjmp.h>`, `jmpbuf-offsets.h`, `<stdint.h>`, and `<unwind.h>`.

## Integration Points

Integrated with cancellation/unwind machinery that must treat `longjmp` targets as stack-frame exits.

## Risks

The risk is wrong comparison direction or adjustment for the Xtensa stack convention, causing cleanup handlers to be skipped or run incorrectly.

## Test/Build Signals

Signals are successful compilation of unwind users and tests involving cancellation or cleanup across setjmp/longjmp boundaries.
