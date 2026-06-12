# Research: sources/newlib-cygwin/newlib/libc/machine/aarch64/memmove.c

## Purpose
provides the `AArch64` size-optimized C fallback hook for the overlap-safe memory copy routine included from the generic string implementation.

## Important APIs/Data Structures
The API is `memmove`. Observed includes: `"../../string/memmove.c"`.

## Control Flow
This file directly includes the generic `memmove` implementation for AArch64 rather than providing a separate assembly body in this source.

## Dependencies
Depends on preprocessor build flags such as `__OPTIMIZE_SIZE__` and `PREFER_SIZE_OVER_SPEED`; ARC stubs also observe `__ARC_RF16__` where present. The included generic string source is referenced textually but not analyzed here.

## Integration Points
This file is listed by the architecture `Makefile.inc` alongside optimized assembly for `memmove`, allowing the build to choose size-first or speed-first implementations without changing public libc symbols.

## Risks
The stub must not emit a duplicate symbol when the assembly implementation is active, and it must include the generic implementation for every configuration where assembly is unavailable or intentionally disabled.

## Test/Build Signals
Build both size-optimized and default configurations, then run libc string tests for `memmove` to verify the selected implementation has identical semantics.
