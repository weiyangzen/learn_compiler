# Research: sources/newlib-cygwin/libgloss/arm/syscall.h

## Purpose
This header defines simulator and RedBoot syscall numbers for ARM libgloss. It is intentionally small and compatible with assembler inclusion.

## Important APIs/Data Structures
It defines `SYS_exit`, `SYS_open`, `SYS_close`, `SYS_read`, `SYS_write`, `SYS_lseek`, `SYS_unlink`, `SYS_getpid`, `SYS_kill`, `SYS_fstat`, argv support calls, selected metadata/time calls, `SYS_link`, and RedBoot extras `SYS_rename`, `SYS_isatty`, and `SYS_system`.

## Control Flow
There is no runtime control flow. The constants are passed to monitor or simulator trap mechanisms by syscall stubs.

## Dependencies
The header is self-contained behind `LIBGLOSS_SYSCALL_H`. Its comments describe compatibility with assembler source and simulator expectations.

## Integration Points
`redboot-syscalls.c` includes it for RedBoot SWI calls. The same numbering is described as a copy of the generic libgloss syscall contract with ARM/RedBoot additions.

## Risks
Changing numbers would break monitor, simulator, and user-code ABI. Adding unsupported calls can create false expectations because several POSIX calls are explicitly not part of the contract.

## Test/Build Signals
Build signals are inclusion from both C and assembler-compatible contexts. Runtime validation requires a simulator/RedBoot monitor that responds correctly to each defined number used by the stubs.
