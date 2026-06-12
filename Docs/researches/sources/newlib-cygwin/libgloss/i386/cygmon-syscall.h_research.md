# Research: sources/newlib-cygwin/libgloss/i386/cygmon-syscall.h

## Purpose
Cygmon syscall macro and number definitions for x86 `int 0x80` monitor calls. i386 Cygmon runtime support: startup, syscall macros, monitor-backed C library shims, and gprof-style profiling support.

## Important APIs/Data Structures
Key macros/constants: `CYGMON_SYSCALL_H`, `__MAX_ERRNO`, `_syscall0`, `_syscall1`, `_syscall2`, `_syscall3`, `_syscall4`, `_syscall5`, `SYS_putTtyChar`, `SYS___sys_exit`, `SYS_read`, `SYS_write`, `SYS___open`, `SYS_close`, `SYS_kill`, `SYS_time`. Syscall number definitions include `SYS_putTtyChar`, `SYS___sys_exit`, `SYS_read`, `SYS_write`, `SYS___open`, `SYS_close`, `SYS_kill`, `SYS_time`, `SYS_gettimeofday`, `SYS___install_signal_handler`, `SYS_profil`, `SYS___get_program_arguments`.

## Control Flow
Macro expansion flow places syscall numbers and arguments in x86 registers, executes `int $0x80`, checks the negative errno range, updates `errno` when needed, and returns the converted value.

## Dependencies
Depends on x86 inline assembly, Cygmon syscall numbers, `cygmon-syscall.h`, and standard newlib headers for errno, file status, time, and profiling data.

## Integration Points
Built by `i386/Makefile.inc` into `cygmon-crt0.o`, `libcygmon.a`, and installed linker script data for Cygmon-hosted programs. Consumers include sibling C/assembly files that need shared constants to match the monitor ABI.

## Risks
Syscall numbers, register conventions, and trap return/errno conventions must match the simulator or monitor exactly.

## Test/Build Signals
The i386 build should produce `cygmon-crt0.o` and `libcygmon.a`; runtime smoke signals are successful Cygmon startup, syscalls, and optional gmon output.
