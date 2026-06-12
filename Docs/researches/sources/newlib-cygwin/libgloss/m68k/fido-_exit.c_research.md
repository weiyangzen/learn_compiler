# Research: sources/newlib-cygwin/libgloss/m68k/fido-_exit.c

## Purpose

Defines Fido low-level program termination as a nonreturning CPU stop loop.

## Important APIs and Data Structures

Exports `_exit(int)` with `noreturn`; uses inline `stop #0x700`.

## Control Flow

It ignores the exit code and loops forever executing the stop instruction with interrupts masked/priority set by the immediate status word.

## Dependencies

Depends on Fido/m68k CPU support for `stop` and a debugger or reset source to recover control.

## Integration Points

Linked into `libfido.a` as the unhosted termination hook for libc `exit`.

## Risks

Exit status is discarded and the CPU will not resume without external intervention. This is unsuitable for hosted status reporting.

## Test and Build Signals

Signals include `_exit` resolving and the target halting after `exit`.
