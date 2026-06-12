# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/sync.h

Purpose: Declares core Cygwin synchronization primitives used before or alongside pthread abstractions. It provides the `muto` lock and an RAII `lock_process` wrapper for serializing process-wide operations.

Important APIs/data structures: `muto` stores a name, synchronization word, waiter count, event handle, visit count, and owner TLS pointer. It exposes `init`, `acquire`, `release`, `acquired`, `upforgrabs`, `grab`, and a bool-like operator. `lock_process` wraps a static `muto locker`, with `init`, constructor acquisition, `release`, destructor release, visit-count conversion, and `force_release`.

Control flow: A `muto` is initialized with a name, then acquired with an optional timeout and released by the owning TLS. `lock_process` acquires the static process lock on construction and releases unless told to skip via `dont_bother` or explicit `release`.

Dependencies: Uses Windows `LONG`, `DWORD`, `HANDLE`, `INFINITE`, `_cygtls`, and `_my_tls`. Friend declarations show integration with descriptor table and FIFO handlers.

Integration points: Signal/fork code uses `lock_process` through `hold_everything`. Process table, descriptor table, FIFO, and other internal subsystems use `muto` when pthread locks are not suitable.

Risks: The comment says `muto` cannot currently be allocated via `new` because of malloc/fork issues. Releasing with the wrong TLS or skipping release incorrectly can deadlock global process operations. Static initialization order requires explicit `lock_process::init`.

Test/build signals: Build should resolve TLS and Windows types. Runtime signals include recursive/owner behavior, timeout acquisition, force release after fork/exit, and fork stress around process-level locking.
