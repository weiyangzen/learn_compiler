# Research: sources/uclibc-ng/libc/misc/pthread/Makefile.in

## Purpose
`Makefile.in` adds a small TLS-backed pthread support object only to shared libc builds with TLS enabled.

## Important APIs/Data Structures
- `MISC_PTHREAD_DIR` and `MISC_PTHREAD_OUT` define source/output roots.
- `libc-shared-$(UCLIBC_HAS_TLS) += $(MISC_PTHREAD_OUT)/tsd.os` selects `tsd.c` only as a shared object.
- `CLEAN_libc/misc/pthread removes o`, `os`, `and oS` objects.

## Control Flow
The file does not use a `CSRC-y` list. Instead, it directly adds the shared-object form of `tsd.c` when `UCLIBC_HAS_TLS` is enabled, because the object provides thread-local storage used by dynamic-loader error handling.

## Dependencies
- Configuration symbol `UCLIBC_HAS_TLS`.
- The listed `tsd.c` source.
- Shared libc object list `libc-shared-y`.

## Integration Points
- Provides `__libc_dl_error_tsd` storage for libpthread/dynamic-loader integration without forcing a separate TLS segment in libpthread.
- Keeps the object out of non-TLS and ordinary static object lists.

## Risks
- Selecting this object without TLS would make the `__thread` variable invalid for the target.
- Omitting it from shared TLS builds can break dynamic-loader error TSD plumbing.
- The direct object path must stay synchronized with the actual source filename.

## Test/Build Signals
- TLS-enabled shared builds should compile `libc/misc/pthread/tsd.os`.
- Non-TLS builds should not add a pthread misc object here.
- Clean should remove all object suffixes in the pthread misc output directory.
