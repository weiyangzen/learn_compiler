# Research: sources/newlib-cygwin/libgloss/arc/nsim-syscall.h

## Purpose

`nsim-syscall.h` defines ARC nSIM hostlink syscall numbers, flag translations, stat layout, and inline syscall-generation macros.

## Important APIs and Data Structures

Important definitions include `SYS_*` syscall numbers, ARC Linux open flag constants, `struct nsim_stat`, and macros such as `_naked_syscall0` through `_naked_syscall6` and `_syscall*` wrappers.

## Control Flow

C syscall implementations include this header to emit ARC trap/hostlink calls with the expected syscall number and argument registers. The header also documents that numbers match old ARCLinux rather than current Linux ARC numbers.

## Dependencies

It depends on `<stdint.h>`, ARC assembly constraints, and the nSIM/CGEN hostlink syscall ABI.

## Integration Points

This header underpins `nsim-syscalls.c` and any direct nSIM syscall wrappers.

## Risks

The ABI is simulator-specific. Confusing these numbers with Linux ARC syscalls or changing struct layout breaks hostlink compatibility.

## Test and Build Signals

Build signals are successful expansion of syscall macros. Runtime signals are nSIM accepting read/write/open/stat/time calls with expected numbers and argument layouts.
