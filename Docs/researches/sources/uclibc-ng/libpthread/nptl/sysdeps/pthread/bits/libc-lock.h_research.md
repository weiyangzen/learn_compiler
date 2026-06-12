# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/pthread/bits/libc-lock.h

## Purpose
Defines the libc-internal locking abstraction for the NPTL build. It lets libc, libpthread, stdio, malloc, and runtime-loader code use one macro API while selecting either low-level futex locks, pthread mutex/rwlock calls, recursive lock state, or weak pthread calls depending on build context.

## Important APIs/data structures
Key types are `__libc_lock_t`, `__libc_lock_recursive_t`, `__rtld_lock_recursive_t`, `__libc_rwlock_t`, and `__libc_key_t`. Important macro families include `__libc_lock_define*`, `__libc_lock_init*`, `__libc_lock_fini`, `__libc_lock_lock`, `__libc_lock_trylock`, `__libc_lock_unlock`, recursive lock operations, rwlock operations, `__libc_once`, cleanup-region macros, TSD helpers, and `__libc_atfork`. The file also declares weak/internal pthread symbols such as `__pthread_mutex_lock`, `__pthread_rwlock_rdlock`, `__pthread_key_create`, and `__pthread_once`.

## Control flow
The header has no standalone runtime entry point; all behavior is macro-expanded at call sites. In libc/libpthread builds, simple locks can map to integer low-level lock words and `lll_*` operations, while non-libc or weak-pthread contexts call pthread entry points when available. Recursive locks track owner and recursion count. Cleanup macros arrange pthread cleanup frames so locks can be released on cancellation.

## Dependencies
Local includes/dependencies: `bits/initspin.h`, `pthread.h`, `stddef.h`, and, in `_LIBC` builds, `lowlevellock.h` and `tls.h`. The implementation depends on low-level lock initializers, pthread type definitions, weak symbol handling, cancellation cleanup frame layout, and TSD support.

## Integration points
This is a central include for many libc subsystems that must become thread-safe without exposing libpthread internals. It is consumed by `stdio-lock.h`, `malloc-machine.h`, and code using libc private locks, and it bridges builds where libpthread is linked strongly, weakly, or not at all.

## Risks
Macro behavior changes across `_LIBC`, `NOT_IN_libc`, `IS_IN_libpthread`, `SHARED`, and `_IO_MTSAFE_IO`; a change can affect only one link mode. Recursive lock owner tracking relies on `THREAD_SELF`; weak pthread calls must remain safe before libpthread initialization; cleanup macros must preserve cancellation semantics. ABI-visible lock storage assumptions also matter for objects placed in BSS or initialized statically.

## Test/build signals
Build signals are successful libc, libpthread, rtld, stdio, and malloc compilation in static and shared configurations. Runtime signals include stdio and malloc stress under threads, atfork handler execution, recursive lock recursion/unlock behavior, cancellation through cleanup regions, and rwlock users under contention.
