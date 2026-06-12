# Research: sources/newlib-cygwin/newlib/libc/stdio/fflush.c

## Purpose
This file implements or helps implement `fflush`, `fflush_unlocked`---flush buffered file output. It belongs to Newlib's libc stdio layer and exposes either public stdio ABI, a reentrant `_r` entry point, an unlocked variant, or an internal helper used by those APIs.

## Important APIs/Data Structures
Visible function entry points are `__sflush_r`, `__sflushw_r`, `_fflush_r`, `fflush`. Public-facing names in this file are `fflush`. Important data structures and typedefs are `_reent`, `that`. The file-level macros are `_fflush_r`, `fflush`, and key stream state appears through `FILE`, struct `_reent`, and flags such as `__IMPL_UNLOCKED__`, `__LARGE64_FILES`, `__SERR`, `__SL64`, `__SLBF`, `__SNBF`, `__SNPT`, `__SOFF`, `__SRD`, `__SWR`.

## Control Flow
The main entry point(s) `__sflush_r`, `__sflushw_r`, `_fflush_r`, `fflush` perform argument/state checks, use the active `FILE` fields or helper calls, and return the standard status, character, count, descriptor, or pointer result for this API.

## Dependencies
This file includes `_ansi.h`, `stdio.h`, `errno.h`, `local.h`; calls/helpers include `_fflush_r`, `_fflush_unlocked_r`, `__sflush_r`, `_REENT_ERRNO`, `_seek64`, `_seek`, `_write`, `__sflushw_r`, `_newlib_flockfile_start`, `_newlib_flockfile_end`, `_fwalk_sglue`; uses stream flags/macros `__IMPL_UNLOCKED__`, `__LARGE64_FILES`, `__SERR`, `__SL64`, `__SLBF`, `__SNBF`, `__SNPT`, `__SOFF`, `__SRD`, `__SWR`. Locking and concurrency cues visible in the source are `normal stream locking`, `explicit file lock`.

## Integration Points
It integrates with `stdio/Makefile.inc` controls when this translation unit is compiled; Newlib reentrancy via `struct _reent` and `_REENT` wrappers; the internal `FILE` layout and stream hooks from `local.h`; shared buffered stream refill/write machinery; the unlocked stdio API surface used inside caller-managed `flockfile` regions. The public wrapper forms are generally omitted when `_REENT_ONLY` is defined, leaving the reentrant implementation for embedded configurations.

## Risks
unlocked variants are only safe when the caller already owns the stream lock; buffered data and large-file offsets must stay consistent with underlying seek hooks; incorrect stream flag transitions can corrupt later stdio reads/writes. Edge cases around EOF, error flags, short transfers, and caller-supplied stream objects are especially important because other stdio routines compose on top of this behavior.

## Test/Build Signals
Expected signals include successful compilation under the `Makefile.inc` condition that lists the file; link-visible symbols for `fflush`; paired locked/unlocked behavior tests on the same stream state. Runtime tests should cover normal success, EOF/error returns, invalid arguments where the source checks them, and configuration variants such as `_REENT_ONLY`, `__SINGLE_THREAD__`, large-file, nano/full formatted-I/O, or unlocked builds when those macros affect the file.
