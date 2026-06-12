# Research: sources/newlib-cygwin/winsup/cygwin/include/sys/strace.h

## Purpose

`sources/newlib-cygwin/winsup/cygwin/include/sys/strace.h` defines the Cygwin strace control ABI, trace category flags, and runtime tracing entry points.

## Important APIs/Data Structures

`_STRACE_*` category flags, `strace`/`strace_printf`/`strace_vprintf`, `strace_toggle`, `strace_save`, and the special activation-address constants used by the tracing interface.

## Control Flow

There is no executable control flow in this header. Consumers include it to obtain constants, structure layouts, inline helpers, and function prototypes; runtime behavior is provided by the corresponding Cygwin runtime or delegated system headers.

## Dependencies

Direct include dependencies are `stdarg.h`, `sys/types.h`. The file also depends on stable Cygwin/newlib type definitions and any provider headers named by those includes.

## Integration Points

Installed under Cygwin include paths, this file is consumed by user programs, libc/newlib code, and Cygwin runtime sources that need the `strace.h` ABI.

## Risks

Changes can break source compatibility, binary structure layout, ioctl/request numbers, or macro values expected by portable Unix code. Guard macros and C++ linkage blocks must remain correct for mixed C/C++ consumers.

## Test/Build Signals

Build signals are successful preprocessing in C and C++ modes and compilation of consumers using the exported constants, structures, and prototypes from `strace.h`.
