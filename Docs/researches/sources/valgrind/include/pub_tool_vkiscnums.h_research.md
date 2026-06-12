# Research: sources/valgrind/include/pub_tool_vkiscnums.h

## Purpose

`pub_tool_vkiscnums.h` exposes system call number constants and a formatting helper to tool C code.

## Important APIs and Data Structures

It includes `pub_tool_vkiscnums_asm.h` to import architecture/OS syscall number constants. It declares `VG_(sysnum_string)(Word sysnum)`, which returns a textual representation of a syscall number, and defines `VG_SYSNUM_STRING(sysnum)` as a macro wrapper around it.

## Control Flow

There is no local runtime flow except calls to `VG_(sysnum_string)`. Compile-time flow comes from the included assembly-compatible syscall-number steering header.

## Dependencies

It depends on `pub_tool_vkiscnums_asm.h` for syscall constants and `pub_tool_basics.h` for `Word`, `HChar`, and `VG_`.

## Integration Points

Syscall wrappers, tracing, diagnostics, error messages, and tool logging can use this header to identify syscalls consistently across architectures.

## Risks

Syscall numbers are platform-specific, so code must not assume constants from one architecture apply to another. `VG_(sysnum_string)` ownership/lifetime is not specified here, so callers should treat the returned string as read-only diagnostic text.

## Test and Build Signals

Signals include syscall-name formatting tests, per-platform compilation of syscall constants, and syscall wrapper diagnostics that show expected names for known syscall numbers.
