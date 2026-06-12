# Research: sources/uclibc-ng/libc/sysdeps/linux/microblaze/__longjmp.S

## Purpose

This assembly file restores a MicroBlaze `jmp_buf` and resumes execution at the saved link register for `longjmp`.

## Important APIs and Data Structures

The important symbol is hidden `__longjmp`. The saved buffer layout matches `bits/setjmp.h` and `setjmp.S`: stack pointer `r1`, link register `r15`, small-data registers, and callee-preserved registers `r18` through `r31` are reloaded from offsets 0 through 68.

## Control Flow

`__longjmp` loads all saved registers from the buffer in `r5`, moves the requested return value from `r6` to `r3`, converts zero to one, and returns through the restored `r15` with a branch delay slot.

## Dependencies

It depends on `sysdep.h` for `ENTRY`/`END` and on the exact MicroBlaze `__jmp_buf` layout used by `setjmp.S`.

## Integration Points

The file integrates with public `longjmp`, `_longjmp`, signal-mask restoration paths, and stack-unwind checks that inspect jump buffers.

## Risks

Offset mismatches with `bits/setjmp.h` or `setjmp.S` will restore the wrong registers. Returning zero from `longjmp` must be corrected to one to satisfy C semantics.

## Test/Build Signals

Build signals are successful assembly and hidden symbol export. Runtime signals include setjmp/longjmp round trips, zero-value longjmp behavior, and preservation of callee-saved registers across the jump.
