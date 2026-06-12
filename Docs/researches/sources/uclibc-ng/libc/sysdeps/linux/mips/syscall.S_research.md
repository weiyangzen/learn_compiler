# Research: sources/uclibc-ng/libc/sysdeps/linux/mips/syscall.S

## Purpose
Implements the variadic `syscall` entry point for MIPS Linux, adapting the libc calling convention to the kernel syscall ABI.

## Important APIs/Data Structures
The important surface includes entry points or functions `syscall`.

## Control Flow
The first user argument is moved into `v0 as the syscall number`, `following arguments are shifted into a0 and onward`, `stack arguments are copied into the kernel-visible argument area`, `then the syscall instruction runs. On return`, `a3 is tested as the MIPS error flag; success returns through ra`, `while failure passes v0 to __syscall_error` with PIC-specific GP setup.

## Dependencies
direct includes `<features.h>`, `<sys/asm.h>`, `<sys/regdef.h>; the mips` Linux kernel ABI and compiler predefined macros for that target; uClibc symbol macros such as weak aliases, hidden definitions, or syscall wrapper helpers when referenced.

## Integration Points
Integrated by inclusion from nearby architecture sources or by the architecture object list in the build system.

## Risks
The stack shuffling differs for `__mips64` and 32-bit MIPS; bad offsets would corrupt arguments for syscalls with more than four parameters. Error handling depends on the kernel preserving the `a3` error convention.

## Test/Build Signals
Signals include cross-assembler success, target or QEMU runtime smoke tests for the exported symbol, syscall errno-path tests when relevant, and unwinder checks where CFI is emitted.
