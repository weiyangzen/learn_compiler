# Research: sources/valgrind/drd/drd_clientreq.c

## Purpose
`drd_clientreq.c` is DRD's client request dispatcher. It receives Valgrind client requests from public annotations, internal intercept wrappers, and core malloc-like requests, then calls the corresponding DRD subsystem.

## Important APIs/Data Structures
The public entry point is `DRD_(clientreq_init)`, which registers `handle_client_request()` through `VG_(needs_client_requests)`. Internally, `handle_core_client_request()` handles Valgrind core allocator requests, while `handle_thr_client_request()` handles DRD, DRD-internal, and compatible Helgrind request IDs. The global `DRD_(g_free_is_write)` controls allocator-request behavior.

## Control Flow
Dispatch first recognizes core tool requests, then DRD/DRD-internal/Helgrind namespaces. The thread request handler maps the running Valgrind thread to a DRD thread, switches on the request ID, and invokes modules for thread lifecycle, mutexes, condition variables, semaphores, barriers, rwlocks, hb annotations, suppressions, tracing, clean memory, and diagnostics. Many synchronization requests call `thread_enter_synchr()` before the modeled operation and `thread_leave_synchr()` after it to avoid nested instrumentation effects.

## Dependencies
The file depends on nearly every DRD subsystem in this batch and adjacent synchronization modules: barriers, condition variables, hb, load/store cleanup, malloc wrappers, mutexes, rwlocks, semaphores, suppression, and thread state. It also uses Valgrind machine/thread/tool interfaces for IP capture and request registration.

## Integration Points
Public macros in `drd.h` and internal request IDs in `drd_clientreq.h` flow into this dispatcher. Intercept files such as `drd_libstdcxx_intercepts.c` emit these requests from simulated client code. `drd_main.c` calls `DRD_(clientreq_init)` during tool initialization.

## Risks
Incorrect argument ordering in either intercept wrappers or dispatch cases will corrupt synchronization state. Unknown DRD request codes are warned about but unhandled. Some Helgrind-compatible request IDs are intentionally accepted for suppression compatibility. The allocator request path reports incompatibility between `--free-is-write=yes` and custom allocator client requests.

## Test/Build Signals
Runtime tests should exercise annotation macros, intercepted pthread operations, custom allocator client requests, and unimplemented annotation diagnostics. A useful build signal is that every internal enum value used by intercept wrappers has a matching dispatch case or is intentionally unsupported.
