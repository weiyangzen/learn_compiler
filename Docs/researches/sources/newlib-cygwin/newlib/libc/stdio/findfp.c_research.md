# Research: sources/newlib-cygwin/newlib/libc/stdio/findfp.c

## Purpose
This file initializes the global stdio stream table and allocates reusable `FILE` slots. It belongs to Newlib's libc stdio layer and exposes either public stdio ABI, a reentrant `_r` entry point, an unlocked variant, or an internal helper used by those APIs.

## Important APIs/Data Structures
Visible function entry points are `stdin_init`, `stdout_init`, `stderr_init`, `sfmoreglue`, `stdio_exit_handler`, `global_stdio_init`, `__sfp`, `cleanup_stdio`, `__sinit`, `__sfp_lock_acquire`, `__sfp_lock_release`, `__fp_lock`, `__fp_unlock`, `__fp_lock_all`, `__fp_unlock_all`. Public-facing names in this file are `stdin_init`, `stdout_init`, `stderr_init`, `sfmoreglue`, `stdio_exit_handler`, `global_stdio_init`, `cleanup_stdio`. Important data structures and typedefs are `_glue`, `_reent`, `glue_with_file`. The file-level macros are `CLEANUP_FILE`, and key stream state appears through `FILE`, struct `_reent`, and flags such as `__FILE`, `__LARGE64_FILES`, `__LOCK_INIT_RECURSIVE`, `__OPTIMIZE_SIZE__`, `__SCLE`, `__SINGLE_THREAD__`, `__SL64`, `__SLBF`, `__SNBF`, `__SNLK`, `__SRD`, `__SRW`.

## Control Flow
Initialization prepares the three standard streams, installs the exit cleanup handler, and scans the linked `_glue` list for a free `FILE`. If no slot is available it allocates more glue, reserves a slot, initializes stream fields, and returns it to open routines.

## Dependencies
This file includes `_ansi.h`, `reent.h`, `stdio.h`, `stdlib.h`, `errno.h`, `string.h`, `fcntl.h`, `sys/lock.h`, `local.h`; calls/helpers include `memset`, `__lock_init_recursive`, `__stextmode`, `_malloc_r`, `_fwalk_sglue`, `__sfp`, `_newlib_sfp_lock_start`, `_newlib_sfp_lock_exit`, `_REENT_ERRNO`, `_newlib_sfp_lock_end`, `_cleanup`, `_REENT_STDIN`, `_REENT_STDOUT`, `_REENT_STDERR`, `__sinit`, `__sfp_lock_acquire`, `_REENT_CLEANUP`, `__sfp_lock_release`; uses stream flags/macros `__FILE`, `__LARGE64_FILES`, `__LOCK_INIT_RECURSIVE`, `__OPTIMIZE_SIZE__`, `__SCLE`, `__SINGLE_THREAD__`, `__SL64`, `__SLBF`, `__SNBF`, `__SNLK`, `__SRD`, `__SRW`, `__SWR`. Locking and concurrency cues visible in the source are `explicit file lock`, `explicit unlock`, `user-controlled no-lock state`, `global FILE-list locking`.

## Integration Points
It integrates with `stdio/Makefile.inc` controls when this translation unit is compiled; Newlib reentrancy via `struct _reent` and `_REENT` wrappers; the internal `FILE` layout and stream hooks from `local.h`; wide-character orientation and multibyte conversion state. The public wrapper forms are generally omitted when `_REENT_ONLY` is defined, leaving the reentrant implementation for embedded configurations.

## Risks
allocation failure must preserve errno and avoid leaking partially initialized cookies or buffers; buffered data and large-file offsets must stay consistent with underlying seek hooks; incorrect stream flag transitions can corrupt later stdio reads/writes. Edge cases around EOF, error flags, short transfers, and caller-supplied stream objects are especially important because other stdio routines compose on top of this behavior.

## Test/Build Signals
Expected signals include successful compilation under the `Makefile.inc` condition that lists the file; link-visible symbols for `stdin_init`, `stdout_init`, `stderr_init`, `sfmoreglue`, `stdio_exit_handler`, `global_stdio_init`, `cleanup_stdio`. Runtime tests should cover normal success, EOF/error returns, invalid arguments where the source checks them, and configuration variants such as `_REENT_ONLY`, `__SINGLE_THREAD__`, large-file, nano/full formatted-I/O, or unlocked builds when those macros affect the file.
