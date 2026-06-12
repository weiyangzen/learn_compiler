# Research: sources/uclibc-ng/libc/sysdeps/linux/mips/clone.S

## Purpose

This assembly file implements the MIPS `clone` wrapper, including ABI-specific argument reshuffling, child stack setup, and child function dispatch.

## Important APIs and Data Structures

Important symbols are `clone`, `__thread_start`, `weak alias __clone`, `syscall number __NR_clone`, `and error backend __syscall_error. It uses MIPS ABI macros such as NESTED`, `SETUP_GP`, `PTR_S`, `PTR_L`, and O32/N32/N64 argument registers.

## Control Flow

The wrapper saves GP as needed, validates function and child stack pointers, reserves child argument space, stores the function and argument on the child stack, reshuffles parent tid, TLS, and child tid arguments for the kernel ABI, issues `syscall`, tests `a3` for errors, returns the PID in the parent, and in the child calls the function then `_exit` with its result.

## Dependencies

It depends on `<sys/asm.h>`, `<sysdep.h>`, `<bits/errno.h>`, MIPS PIC/GP conventions, and the Linux clone syscall ABI.

## Integration Points

It is the MIPS libc backend for thread/process creation and must cooperate with pthread TLS setup, TID addresses, and application direct `clone` use.

## Risks

The argument shuffle differs between O32 and newer ABIs. GP save/restore is critical under PIC, and returning from the child function instead of exiting would run on a synthetic stack frame.

## Test/Build Signals

Build signals are successful assembly for O32/N32/N64 and PIC/non-PIC. Runtime signals include invalid argument `EINVAL`, parent/child return split, TLS/TID pointer behavior, and child exit status propagation.
