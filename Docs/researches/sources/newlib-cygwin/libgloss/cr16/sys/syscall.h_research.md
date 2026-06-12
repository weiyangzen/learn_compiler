# Research: sources/newlib-cygwin/libgloss/cr16/sys/syscall.h

## Purpose

`sys/syscall.h` records CR16 simulator syscall numbers. The comments state that these values match the simulator port and differ from Linux syscall numbers, allowing correct simulator syscall table generation.

## Important APIs and Data Structures

- Include guard `_SYS_SYSCALL_H_`.
- Defines syscall IDs such as `SYS_getpid`, `SYS_isatty`, `SYS_fstat`, `SYS_stat`, `SYS_kill`, `SYS_time`, `SYS_open`, `SYS_close`, `SYS_read`, `SYS_write`, `SYS_lseek`, `SYS_rename`, `SYS_unlink`, and `SYS_exit`.
- The file is safe for assembler inclusion because it contains preprocessor definitions only.

## Control Flow

There is no runtime control flow. Including this header makes CR16 simulator syscall constants available to C or assembler sources and to tooling that scans target syscall definitions.

## Dependencies

The constants must stay synchronized with the CR16 simulator port's syscall numbering and any generated `sim/common/nltvals.def` expectations. The header itself has no external include dependencies.

## Integration Points

Low-level CR16 libgloss stubs include `<sys/syscall.h>` for service-related definitions in this source tree. Simulator generation and runtime dispatch use the `SYS_*` values as the numeric contract for host-backed services.

## Risks

Changing a number without matching simulator changes breaks syscall dispatch. The header defines `SYS_create` rather than the more common `SYS_creat`, so consumers must use the exact names present. It does not define the `SVC_*` names used by several CR16 sources, implying those may come from another installed or generated target header in the full build context.

## Test and Build Signals

Signals include simulator syscall table generation using these values, successful compilation of C and assembler consumers, and runtime tests where open/read/write/exit service numbers reach the intended simulator operations.
