# Research: sources/uclibc-ng/libc/sysdeps/linux/csky/csky_clone.S

## Purpose
Implements the csky clone entry path that maps libc clone arguments onto the Linux syscall ABI and child trampoline convention. The source is 28 lines / 418 bytes and belongs to the C-SKY Linux/uClibc-ng architecture port subset requested for group_007339.

## Important APIs/Data Structures
- Assembly/exported symbols: `exit`, `0`, `start_thread`.

## Control Flow
The wrapper validates or arranges the child stack and function argument convention, enters the Linux clone syscall, returns directly in the parent, and in the child branch invokes the requested function before exiting through the syscall path.

## Dependencies
- Includes: `<sysdep.h>`.
- Depends on the csky Linux kernel ABI, uClibc-ng sysdeps include ordering, and the target assembler/compiler accepting the architecture-specific syntax..
- Assembly dependencies include register naming, syscall trap instruction encoding, ELF symbol visibility macros, and linker section placement..

## Integration Points
- Compiled into the architecture-specific libc object set and reached through standard libc symbols or internal low-level hooks.
- Integrates with pthread/process creation paths and the Linux clone syscall contract.

## Risks
- Register save/restore mistakes, stack alignment errors, or wrong branch delay/return conventions can corrupt execution in ways that are hard to diagnose.
- Process-creation bugs can surface as child stack corruption, lost TLS setup, double returns, or incorrect errno propagation.

## Test/Build Signals
- Build signal: compile or assemble this file as part of the uClibc-ng csky sysdeps build with the target cross toolchain.
- Runtime signal: run clone/thread creation smoke tests that verify parent return, child function execution, TLS handling, and errno on invalid stacks.
