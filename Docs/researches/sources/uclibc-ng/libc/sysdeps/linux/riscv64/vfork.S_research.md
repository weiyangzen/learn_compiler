# Research: sources/uclibc-ng/libc/sysdeps/linux/riscv64/vfork.S

## Purpose
This assembly file implements process/thread creation primitives for the `riscv64` port. It adapts libc `clone`/`vfork` ABI calls to the Linux kernel calling convention and returns through the correct parent/child paths.

## Important APIs/Data Structures
- Assembly entries/macros: `__vfork`.
- Aliases/visibility: `vfork`, `__vfork`, `vfork`.
- Macros/constants: `__ASSEMBLY__`.

## Control Flow
The assembly validates required arguments, performs the kernel trap with architecture registers populated, branches on negative errno-style returns, and separates parent return from child startup. Child flow invokes the supplied function or resumes from the fork point as required.

## Dependencies
Direct includes: `sys/asm.h`, `sysdep.h`, `linux/sched.h`, `asm/signal.h. External coupling: Linux syscall numbers and the uClibc INLINE_SYSCALL/PSEUDO` errno machinery.

## Integration Points
Exported into libc as an architecture implementation of a POSIX or Linux primitive and called directly by applications through the public libc symbol.

## Risks
Register-save mistakes, missing CFI, or stack misalignment can corrupt caller state and are hard to diagnose outside target hardware or emulation. PIC/shared-library paths and errno branches must match the surrounding sysdep macros for static and shared builds. Thread creation code has high concurrency risk because parent and child share partial state around the kernel return boundary.

## Test/Build Signals
Assemble and link the `riscv64` libc objects in both static and shared configurations; smoke tests should execute the exported symbol under qemu or target hardware. Thread/process tests should verify parent/child return values, errno on invalid input, stack alignment, TLS handoff if applicable, and child function exit behavior.
