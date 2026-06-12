# Research: sources/newlib-cygwin/newlib/libc/include/sys/reent.h

## Purpose
This header defines Newlib's reentrancy state model, including per-thread/per-context libc state, stdio internals, atexit state, random/locale/multibyte buffers, and access macros. It is central to making libc functions usable in embedded, single-threaded, multithreaded, and thread-local configurations.

## Important APIs/Data Structures
Major structures include `_Bigint`, `__tm`, `_on_exit_args`, `_atexit`, `__sbuf`, `__sFILE`/large-file variants, `_glue`, `_rand48`, `_mprec`, `_misc_reent`, and `struct _reent`. Important macros initialize and access fields: `_REENT_INIT`, `_REENT_INIT_PTR`, `_REENT_CHECK_*`, `_REENT_ERRNO`, `_REENT_STDIN`, `_REENT_STDOUT`, `_REENT_STDERR`, `_REENT_RAND48_*`, `_REENT_MP_*`, and `_GLOBAL_REENT`. Externs include `_impure_ptr`, `_impure_data`, thread-local state variables when enabled, `__atexit`, `__stdio_exit_handler`, `_reclaim_reent`, and `_fwalk_sglue`.

## Control Flow
Compile-time control selects small reent, backward-compatible layout, thread-local reent, Cygwin large-file compatibility, custom file I/O, and single-thread locking. Runtime-like macro flow lazily allocates substructures in small reent mode through `_REENT_CHECK`, initializes default state with `_REENT_INIT*`, and maps field access either to a `_reent` pointer or thread-local storage.

## Dependencies
It includes `_ansi.h`, `stddef.h`, `sys/cdefs.h`, `sys/_types.h`, and conditionally `sys/types.h`, `sys/lock.h`, `assert.h`, and `sys/custom_file.h`. It depends on `sys/config.h` decisions indirectly through `_types.h` and on lock definitions for stdio safety.

## Integration Points
`errno`, stdio, stdlib conversion routines, time functions, locale, multibyte conversion, random functions, signal cleanup, and exit handlers all integrate through this header. It is the bridge between public functions and Newlib's per-thread or global state.

## Risks
This is high ABI-risk code: structure layout, field order, and macro mapping affect binary compatibility and target ports. Small reent lazy allocation can fail and must be checked. Thread-local mode changes `_REENT` semantics and requires all TLS externs to be defined consistently by the implementation.

## Test/Build Signals
Signals include full Newlib builds under `_REENT_SMALL`, `_REENT_BACKWARD_BINARY_COMPAT`, `_REENT_THREAD_LOCAL`, `__SINGLE_THREAD__`, Cygwin, and large-file configurations. Runtime tests should stress `errno`, stdio, locale, multibyte state, rand48, dtoa/mprec allocation, atexit cleanup, and `_reclaim_reent`.
