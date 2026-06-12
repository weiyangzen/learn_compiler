# Research: sources/newlib-cygwin/newlib/libc/stdio/getc.c

## Purpose
This file implements or helps implement `getc`---read a character (macro). It belongs to Newlib's libc stdio layer and exposes either public stdio ABI, a reentrant `_r` entry point, an unlocked variant, or an internal helper used by those APIs.

## Important APIs/Data Structures
Visible function entry points are `_getc_r`, `getc`. Public-facing names in this file are `getc`. Important data structures and typedefs are `_reent`. The file-level macros are none visible in this file, and key stream state appears through `FILE`, struct `_reent`, and flags such as none visible in this file.

## Control Flow
The main entry point(s) `_getc_r`, `getc` perform argument/state checks, use the active `FILE` fields or helper calls, and return the standard status, character, count, descriptor, or pointer result for this API.

## Dependencies
This file includes `_ansi.h`, `stdio.h`, `local.h`; calls/helpers include `_getc_r`, `_newlib_flockfile_start`, `__sgetc_r`, `_newlib_flockfile_end`. Locking and concurrency cues visible in the source are `normal stream locking`, `explicit file lock`.

## Integration Points
It integrates with `stdio/Makefile.inc` controls when this translation unit is compiled; Newlib reentrancy via `struct _reent` and `_REENT` wrappers; the internal `FILE` layout and stream hooks from `local.h`; shared buffered stream refill/write machinery. The public wrapper forms are generally omitted when `_REENT_ONLY` is defined, leaving the reentrant implementation for embedded configurations.

## Risks
buffered data and large-file offsets must stay consistent with underlying seek hooks. Edge cases around EOF, error flags, short transfers, and caller-supplied stream objects are especially important because other stdio routines compose on top of this behavior.

## Test/Build Signals
Expected signals include successful compilation under the `Makefile.inc` condition that lists the file; link-visible symbols for `getc`. Runtime tests should cover normal success, EOF/error returns, invalid arguments where the source checks them, and configuration variants such as `_REENT_ONLY`, `__SINGLE_THREAD__`, large-file, nano/full formatted-I/O, or unlocked builds when those macros affect the file.
