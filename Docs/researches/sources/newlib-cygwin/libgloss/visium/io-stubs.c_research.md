# Research: sources/newlib-cygwin/libgloss/visium/io-stubs.c

## Purpose

This file fills unsupported POSIX surface area for Visium with deterministic stubs.

## Important APIs/Data Structures

- Stubs include `chdir`, `chmod`, directory APIs, `execv`, `fcntl`, `fork`, `getcwd`, `getppid`, `link`, `nanosleep`, `readlink`, `rmdir`, `symlink`, `times`, `ttyname`, `utime`, `wait`, and `waitpid`.
- Most unsupported calls set `ENOSYS`; `fork` uses `EAGAIN`, `link` uses `EMLINK`, `getcwd` returns an empty string, `nanosleep` succeeds with zero remaining time.

## Control Flow

Each function returns a fixed result without consulting the host or hardware. The only state mutation is setting `errno` or writing trivial output buffers.

## Dependencies

It depends on standard POSIX headers for the declared types and errno values.

## Integration Points

`Makefile.inc` includes this file in the hosted source set for `libsim.a` and `libdebug.a`.

## Risks

The stubs are intentionally incomplete; some functions report success without actually waiting or resolving paths. Programs may misinterpret `getcwd` or `ttyname` as meaningful.

## Test/Build Signals

A symbol-coverage link test is the main build signal. Runtime checks should verify documented errno values for unsupported APIs.
