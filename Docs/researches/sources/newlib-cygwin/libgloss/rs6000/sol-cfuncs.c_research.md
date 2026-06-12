# Research: sources/newlib-cygwin/libgloss/rs6000/sol-cfuncs.c

## Purpose
C-side compatibility helpers for a Solaris-hosted RS/6000 libgloss variant, including errno, sbrk, isatty, and stat conversion.

## Important APIs/Data Structures
Important functions include `__errno`, `_cerror`, `fstat`, `getcwd`, `getrusage`, `isatty`, `lstat`, `sbrk`, `solaris_to_newlib_stat`, `stat`, `trace`, `trace1`. Defines Solaris-compatible scalar typedefs, `struct solaris_stat`, `struct solaris_termios`, and conversion logic into newlib `struct stat`.

## Control Flow
Syscall assembly returns errors through `_cerror`; `sbrk` tracks `curbrk` and calls `brk`; `isatty` probes `ioctl`; `stat`/`fstat` call Solaris syscalls into Solaris layouts and convert fields for newlib callers.

## Dependencies
Depends on Solaris syscall wrappers from `sol-syscall.S`, newlib headers, and matching Solaris structure layouts.

## Integration Points
Intended for the commented Solaris BSP path in the RS/6000 makefile.

## Risks
The Solaris support is disabled in the visible makefile and may be stale. Structure layout drift breaks stat conversion.

## Test/Build Signals
If re-enabled, Solaris BSP link tests and stat/isatty/sbrk smoke tests validate it.
