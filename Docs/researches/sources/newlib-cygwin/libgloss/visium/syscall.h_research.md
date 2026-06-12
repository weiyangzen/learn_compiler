# Research: sources/newlib-cygwin/libgloss/visium/syscall.h

## Purpose

`syscall.h` defines Visium hosted syscall action numbers used by `syscalls.c`.

## Important APIs/Data Structures

- Guard macro: `LIBGLOSS_SYSCALL_H`.
- Defines `SYS_null`, `SYS_exit`, `SYS_open`, `SYS_close`, `SYS_read`, `SYS_write`, `SYS_lseek`, `SYS_rename`, `SYS_unlink`, `SYS_fstat`, `SYS_stat`, `SYS_gettimeofday`, `SYS_isatty`, and `SYS_system`.

## Control Flow

The header provides constants only; there is no executable flow.

## Dependencies

It is consumed by `syscalls.c` and its `TARGET_SIM` variant.

## Integration Points

The constants are the ABI between Visium libgloss and the simulator/debug hosting layer.

## Risks

Renumbering breaks host communication. The file does not describe argument layout, so callers must stay aligned with `syscalls.c`.

## Test/Build Signals

Build signal is successful inclusion in hosted syscall objects; runtime signal is each action reaching the expected host service.
