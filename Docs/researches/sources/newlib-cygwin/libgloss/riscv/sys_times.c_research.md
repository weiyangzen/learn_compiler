# Research: sources/newlib-cygwin/libgloss/riscv/sys_times.c

## Purpose
Provides the RISC-V normal syscall implementation for `times` in newlib/libgloss.

## Important APIs/Data Structures
Important functions include `_times`. The wrapper uses newlib syscall naming, target syscall constants, and any POSIX structures in the function signature.

## Control Flow
The wrapper snapshots `_gettimeofday` on first use, computes elapsed microseconds on later calls, and populates `struct tms` fields from that elapsed time.

## Dependencies
Depends on `_gettimeofday`, `<sys/times.h>`, and `CLOCKS_PER_SEC` assumptions.

## Integration Points
Built into RISC-V `libgloss.a` and `libsim.a` as the low-level libc hook for `times`.

## Risks
This is elapsed wall time, not true per-process CPU accounting.

## Test/Build Signals
Successful compilation plus a RISC-V simulator/proxy-kernel smoke test for `times` or the libc API above it are the relevant signals.
