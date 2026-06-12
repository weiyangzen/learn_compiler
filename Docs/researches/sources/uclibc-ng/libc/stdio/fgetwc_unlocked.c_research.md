# Research: sources/uclibc-ng/libc/stdio/fgetwc_unlocked.c

## Purpose
Selector file that builds unlocked wide input symbols from `fgetwc.c`.

## Important APIs/Data Structures
Defines `__DO_UNLOCKED` and includes `fgetwc.c`.

## Control Flow
Runtime behavior is the wide unlocked branch in `fgetwc.c`.

## Dependencies
Depends on `fgetwc.c`, `_stdio.h`, and wchar configuration.

## Integration Points
Provides `fgetwc_unlocked`/`getwc_unlocked` symbols where wide support is enabled.

## Risks
Must only build in configurations that support wchar; otherwise wide APIs should be absent.

## Test/Build Signals
Build should export wide unlocked symbols in wchar builds; runtime tests mirror `fgetwc.c`.
