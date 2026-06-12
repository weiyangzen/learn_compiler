# Research: sources/newlib-cygwin/libgloss/i960/syscall.h

## Purpose
Target-local syscall-number table used by trap or monitor veneers in this libgloss family. Intel i960 mon960 runtime support: crt0 registration, simulator/monitor syscall veneers, and simple libc glue.

## Important APIs/Data Structures
Key macros/constants: `LIBGLOSS_SYSCALL_H`, `SYS_exit`, `SYS_open`, `SYS_close`, `SYS_read`, `SYS_write`, `SYS_lseek`, `SYS_unlink`, `SYS_getpid`, `SYS_kill`, `SYS_fstat`, `SYS_argvlen`, `SYS_argv`, `SYS_chdir`, `SYS_stat`, `SYS_chmod`. Syscall number definitions include `SYS_exit`, `SYS_open`, `SYS_close`, `SYS_read`, `SYS_write`, `SYS_lseek`, `SYS_unlink`, `SYS_getpid`, `SYS_kill`, `SYS_fstat`, `SYS_sbrk`, `SYS_argvlen`, `SYS_argv`, `SYS_chdir`, `SYS_stat`, `SYS_chmod`.

## Control Flow
Control flow follows the local target-support role: setup functions initialize state or metadata, service functions translate newlib calls into target monitor operations, and helper routines return simple status values to the caller.

## Dependencies
Depends on mon960 syscall numbers, `asm.h` entry macros, monitor `calls` conventions, and linker-provided heap end symbols.

## Integration Points
Built by `i960/Makefile.inc` into `crt0.o`, `mon960.ld`, and `libmon960.a` for i960 monitor/simulator targets. Consumers include sibling C/assembly files that need shared constants to match the monitor ABI.

## Risks
Syscall numbers, register conventions, and trap return/errno conventions must match the simulator or monitor exactly.

## Test/Build Signals
The i960 build should produce `crt0.o` and `libmon960.a`; monitor smoke tests are read/write/open/close/lseek calls through mon960 veneers.
