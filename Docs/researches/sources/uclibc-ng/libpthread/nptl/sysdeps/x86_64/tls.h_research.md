# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/x86_64/tls.h

## Purpose

`tls.h` defines the x86_64 NPTL thread-local storage ABI used by uClibc-ng pthread code, libc TLS accessors, the dynamic loader, and libthread_db.

## Important APIs/Data Structures

The key structures are `dtv_t` and `tcbhead_t`, with the thread descriptor placed at the thread pointer through `TLS_TCB_AT_TP`. Important macros include `TLS_INIT_TP`, `THREAD_SELF`, `THREAD_DTV`, `THREAD_GETMEM`, `THREAD_SETMEM`, `THREAD_ATOMIC_CMPXCHG_VAL`, `THREAD_GSCOPE_*`, and `DB_THREAD_SELF`.

## Control Flow

`TLS_INIT_TP` initializes the TCB header, sets `self`, and issues `arch_prctl(ARCH_SET_FS)` with inline `syscall`. Later access macros read and write `struct pthread` fields through `%fs` offsets, with specialized paths for 1, 4, and 8 byte members. Atomic helpers use `lock;`-prefixed x86 instructions when not building UP.

## Dependencies

The header depends on `descr.h`, `sysdep.h`, kernel feature macros, `asm/prctl.h`, word-size definitions, and SSE types for rtld save space. libthread_db consumes its `DB_THREAD_SELF` metadata through `db_info.c`.

## Integration Points

It is an architecture contract between pthread startup, libc internals, the dynamic linker, cancellation/cleanup code, and debugger support. Any user of `THREAD_SELF` or `THREAD_GETMEM` relies on the exact `struct pthread` layout and `%fs` base installed here.

## Risks

The main risks are ABI drift in `tcbhead_t`, incorrect alignment for AVX/SSE save space, use of unsupported member sizes in TLS access macros, and failure to set `%fs` before TLS-dependent code runs. The inline assembly is sensitive to PIC constraints and x86_64 register clobbers.

## Test/Build Signals

Build signals include successful x86_64 NPTL compilation, generated thread_db descriptors for `DB_THREAD_SELF`, and runtime smoke tests that create threads, access `errno`/`__thread` storage, and exercise cancellation or dynamic TLS.
