# Research: sources/uclibc-ng/libc/stdio/fgetws_unlocked.c

## Purpose
Selector file that builds `fgetws_unlocked` from `fgetws.c`.

## Important APIs/Data Structures
Defines `__DO_UNLOCKED` and includes `fgetws.c`.

## Control Flow
Runtime behavior is the unlocked wide string loop in `fgetws.c`.

## Dependencies
Depends on `fgetws.c`, `_stdio.h`, and wide input support.

## Integration Points
Provides the unlocked wide string API in wchar builds.

## Risks
Macro or feature-gate mistakes can expose wide symbols in non-wchar builds or omit them in wchar builds.

## Test/Build Signals
Build should export `fgetws_unlocked`; tests mirror `fgetws.c`.
