# Research: sources/newlib-cygwin/newlib/libc/machine/spu/sys/linux_syscalls.h

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/spu/sys/linux_syscalls.h` defines Linux syscall numbers used by SPU syscall wrappers.

## Important APIs and Data Structures

- Assembly or exported labels detected: `Author`.
- Important macros: `__LINUX_SYSCALLS_H`, `__NR__llseek`, `__NR__newselect`, `__NR_access`, `__NR_adjtimex`, `__NR_alarm`, `__NR_bdflush`, `__NR_brk`, `__NR_capget`, `__NR_capset`, `__NR_chdir`, `__NR_chmod`.
- Direct includes: `sys/types.h`.

## Control Flow

This file is consumed by inclusion or by the build system; there is no standalone runtime control flow beyond macro expansion, declarations, or exported assembly entry points.

## Dependencies

The file depends on direct includes `sys/types.h`.

## Integration Points

This file contributes SPU machine-specific headers or utility code consumed by the rest of the SPU libc port.

## Risks

Numeric constants and structure layouts must remain ABI-compatible with SPU/Linux expectations.

## Test and Build Signals

Source size signal: 310 lines. header consumers should compile under C and C++ where guarded and validate ABI constants against target headers.
