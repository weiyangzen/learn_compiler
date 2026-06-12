# Research: sources/uclibc-ng/libc/sysdeps/linux/xtensa/vfork.S

## Purpose

Implements Xtensa `vfork` using the Linux `clone` syscall with `CLONE_VM | CLONE_VFORK | SIGCHLD` while avoiding an ordinary caller stack frame.

## Important APIs/Data Structures

Exports hidden `__vfork`, weak-aliases `vfork`, and uses `SYS_ify(clone)`, `CLONE_VM`, `CLONE_VFORK`, `SIGCHLD`, and the pseudo syscall error path. The windowed ABI path uses a jump table keyed from call size.

## Control Flow

For windowed ABI it preserves the caller return address, selects a return path for call4/call8/call12, performs `clone` with child stack zero, restores caller registers, and jumps back or enters the error handler. The call0 ABI path performs the same syscall with simpler return handling.

## Dependencies

Depends on `sysdep.h`, `<sys/syscall.h>`, `<bits/signum.h>`, `<linux/sched.h>`, and Xtensa ABI register-window behavior.

## Integration Points

Integrated with process creation and exec flows as the architecture-specific public `vfork` implementation.

## Risks

The main risks are stack-frame creation, return-address corruption, and wrong clone flags. Any of these can violate `vfork` semantics or deadlock/corrupt the parent address space.

## Test/Build Signals

Signals are assembly for both ABIs and runtime vfork tests where the child execs/exits and the parent resumes with a pid while errors set errno.
