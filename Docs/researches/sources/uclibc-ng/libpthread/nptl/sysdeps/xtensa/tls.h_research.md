# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/xtensa/tls.h

## Purpose

`tls.h` defines the Xtensa NPTL TLS layout, thread pointer operations, and thread descriptor access macros.

## Important APIs/Data Structures

The key types are `dtv_t` and `tcbhead_t`. Important macros include `TLS_DTV_AT_TP`, `TLS_PRE_TCB_SIZE`, `INSTALL_DTV`, `INSTALL_NEW_DTV`, `TLS_INIT_TP`, `THREAD_DTV`, `THREAD_SELF`, `DB_THREAD_SELF`, `THREAD_GETMEM`, `THREAD_SETMEM`, and `THREAD_GSCOPE_*`.

## Control Flow

`TLS_INIT_TP` writes the Xtensa `threadptr` special register. `THREAD_SELF` reads `threadptr` and subtracts one `struct pthread`, because the TLS blocks start after the TCB and the pthread descriptor lives before it. DTV access reads or writes the `dtv` field in `tcbhead_t`.

## Dependencies

It depends on `sysdep.h`, the local `descr.h` path, atomic/futex helpers used by global-scope macros, and generated `tcb-offsets.h` for assembler consumers.

## Integration Points

This header is the Xtensa contract for compiler TLS, NPTL internals, libc static TLS, dynamic loader lookup state, and libthread_db's ability to locate `THREAD_SELF`.

## Risks

The pointer arithmetic in `THREAD_SELF` is ABI-critical. A mismatch among `TLS_PRE_TCB_SIZE`, `TLS_TCB_SIZE`, and `struct pthread` placement would break every thread-local access. Global-scope flag futex wakeups also depend on correct `header.gscope_flag` layout.

## Test/Build Signals

Signals include successful Xtensa NPTL builds, generated thread_db self-location metadata, and runtime `__thread`, `errno`, `pthread_self`, and dynamic-loader global-scope tests.
