# Research: sources/uclibc-ng/libpthread/nptl_db/Makefile.in

## Purpose

`Makefile.in` defines how `libthread_db` sources, headers, archives, and shared objects are built.

## Important APIs/Data Structures

Important variables include `CFLAGS-libpthread/nptl_db`, `LIBPTHREAD_SO`, `libthread_db_FULL_NAME`, `libthread_db_SRC`, `libthread_db_OBJ`, `libthread_db-so-y`, `lib-a-$(PTHREADS_DEBUG_SUPPORT)`, `lib-so-$(PTHREADS_DEBUG_SUPPORT)`, and `nptl_db_headers`.

## Control Flow

The make logic selects all `td_*.c` files plus `fetch-value.c`, optionally filters `td_ta_setconcurrency.c`, builds PIC and archive variants, links `libthread_db-$(VERSION).so`, installs a generated include symlink for `thread_db.h`, and defines clean rules.

## Dependencies

It depends on top-level uClibc variables, `$(libc.depend)`, linker feature checks, `PTHREADS_DEBUG_SUPPORT`, `DOPIC`, `VERSION`, and the NPTL/ldso include directories.

## Integration Points

This is the build integration point for the debugger library consumed by GDB-like tools through the proc-service interface.

## Risks

Risks include source glob changes silently adding/removing exported debugger APIs, a wrong `LIBPTHREAD_SO` soname causing symbol lookup failures, and header symlink drift. Filtering legacy APIs must match configured ABI expectations.

## Test/Build Signals

Signals are `libthread_db.a`, `libthread_db.so`, and `include/thread_db.h` creation when `PTHREADS_DEBUG_SUPPORT` is enabled, plus clean removal of `*.o`, `*.oS`, and archives.
