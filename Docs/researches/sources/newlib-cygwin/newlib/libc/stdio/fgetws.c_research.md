# Research: sources/newlib-cygwin/newlib/libc/stdio/fgetws.c

## Purpose
This file implements or helps implement `fgetws`, `fgetws_unlocked`---get wide character string from a file or stream. It belongs to Newlib's libc stdio layer and exposes either public stdio ABI, a reentrant `_r` entry point, an unlocked variant, or an internal helper used by those APIs.

## Important APIs/Data Structures
Visible function entry points are `flockfile`, `fgetws`. Public-facing names in this file are `flockfile`, `fgetws`. Important data structures and typedefs are `_reent`. The file-level macros are `_fgetws_r`, `fgetws`, and key stream state appears through `FILE`, struct `_reent`, and flags such as `__IMPL_UNLOCKED__`.

## Control Flow
The function validates the requested length, locks the stream, refills as needed, copies until newline or capacity, NUL-terminates the destination, and preserves partial-line semantics at EOF.

## Dependencies
This file includes `_ansi.h`, `reent.h`, `errno.h`, `stdio.h`, `string.h`, `wchar.h`, `local.h`; calls/helpers include `_fgetws_r`, `_fgetws_unlocked_r`, `_newlib_flockfile_start`, `__srefill_r`, `memchr`, `_mbsnrtowcs_r`, `_newlib_flockfile_exit`, `_newlib_flockfile_end`; uses stream flags/macros `__IMPL_UNLOCKED__`. Locking and concurrency cues visible in the source are `normal stream locking`, `lock release on all exits`, `explicit file lock`.

## Integration Points
It integrates with `stdio/Makefile.inc` controls when this translation unit is compiled; Newlib reentrancy via `struct _reent` and `_REENT` wrappers; the internal `FILE` layout and stream hooks from `local.h`; shared buffered stream refill/write machinery; the unlocked stdio API surface used inside caller-managed `flockfile` regions; wide-character orientation and multibyte conversion state. The public wrapper forms are generally omitted when `_REENT_ONLY` is defined, leaving the reentrant implementation for embedded configurations.

## Risks
unlocked variants are only safe when the caller already owns the stream lock. Edge cases around EOF, error flags, short transfers, and caller-supplied stream objects are especially important because other stdio routines compose on top of this behavior.

## Test/Build Signals
Expected signals include successful compilation under the `Makefile.inc` condition that lists the file; link-visible symbols for `flockfile`, `fgetws`; paired locked/unlocked behavior tests on the same stream state; wide-character and orientation tests under multibyte locales. Runtime tests should cover normal success, EOF/error returns, invalid arguments where the source checks them, and configuration variants such as `_REENT_ONLY`, `__SINGLE_THREAD__`, large-file, nano/full formatted-I/O, or unlocked builds when those macros affect the file.
