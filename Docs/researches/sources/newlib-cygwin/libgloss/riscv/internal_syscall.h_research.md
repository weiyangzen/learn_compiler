# Research: sources/newlib-cygwin/libgloss/riscv/internal_syscall.h

## Purpose
Provides inline RISC-V Linux/proxy-kernel syscall plumbing for normal libgloss syscall wrappers.

## Important APIs/Data Structures
Defines `__internal_syscall`, `__syscall_error`, `_syscall_errno`, and macro `syscall_errno`. It binds arguments to `a0`-`a5` and the syscall id to `a7` or `t0` depending on ABI mode.

## Control Flow
Callers pass a syscall number and up to six arguments; inline assembly executes `ecall`, returns raw `a0`, and wrapper code translates negative errno-style results into `errno` and `-1`.

## Dependencies
Depends on `<errno.h>`, RISC-V register ABI, `ecall` handling by the execution environment, and syscall numbers from `machine/syscall.h`.

## Integration Points
Included by `sys_*.c` RISC-V wrappers that build `libgloss.a` and `libsim.a`.

## Risks
Incorrect clobbers or argument count handling can corrupt caller state. The host/kernel ABI must match the syscall-number header.

## Test/Build Signals
Compiling all `sys_*.c` wrappers and running basic open/read/write/exit tests under the RISC-V simulator are key signals.
