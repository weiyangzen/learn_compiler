# Research: sources/newlib-cygwin/newlib/libc/include/sys/stdio.h

## Purpose
This internal stdio helper header defines stream locking macros used by Newlib's stdio implementation. It connects `FILE` internals from `sys/reent.h` with the lock abstraction from `sys/lock.h`.

## Important APIs/Data Structures
Important macros include `_flockfile(fp)` and `_funlockfile(fp)`. In multithreaded builds, they acquire or release `fp->_lock` unless the `__SSTR` flag marks an internal string stream. In single-threaded builds they are no-ops.

## Control Flow
Macro flow checks `_flags & __SSTR` before touching the lock, avoiding lock operations on string-backed private streams. Compile-time control selects real lock calls when `__SINGLE_THREAD__` is not defined.

## Dependencies
It includes `sys/lock.h` and `sys/reent.h` for lock operations, `__FILE` layout, and stdio flag definitions.

## Integration Points
Newlib stdio functions use these macros to guard shared stream state. They integrate with retarget locks in multithreaded ports and with `_reent`/`FILE` layout decisions.

## Risks
The macros assume `fp` is a valid pointer to a Newlib `FILE` structure with `_flags` and `_lock`. Calling them on custom or uninitialized streams can crash. Missing `__SSTR` handling would try to lock streams that never initialized locks.

## Test/Build Signals
Tests should compile stdio with and without `__SINGLE_THREAD__`, and run concurrent `fprintf`/`fread`/`fflush` stress tests. String stream tests should cover `sprintf`/`sscanf` paths without requiring initialized locks.
