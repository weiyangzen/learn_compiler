# Research: sources/newlib-cygwin/libgloss/riscv/sys_sbrk.c

## Purpose
Provides the RISC-V normal syscall implementation for `sbrk` in newlib/libgloss.

## Important APIs/Data Structures
Important functions include `_sbrk`. The wrapper uses newlib syscall naming, target syscall constants, and any POSIX structures in the function signature.

## Control Flow
The file has simulator and non-simulator branches: one grows a local heap from `_end`, while the other uses `SYS_brk` to negotiate process break values.

## Dependencies
Depends on linker `_end`, `USING_SIM_SPECS`, and either local memory layout or host `brk` support.

## Integration Points
Built into RISC-V `libgloss.a` and `libsim.a` as the low-level libc hook for `sbrk`.

## Risks
Heap/stack collision checks are limited in the local branch; host `brk` rejection must translate cleanly to `ENOMEM`.

## Test/Build Signals
Successful compilation plus a RISC-V simulator/proxy-kernel smoke test for `sbrk` or the libc API above it are the relevant signals.
