# Research: sources/valgrind/drd/drd_barrier.h

## Purpose
`drd_barrier.h` declares DRD's internal barrier model interface. It lets client-request dispatch and memory cleanup code notify the barrier subsystem about initialization, destruction, wait phases, and tracing.

## Important APIs/Data Structures
The header forward-declares `struct barrier_info` and exposes `DRD_(barrier_set_trace)`, `DRD_(barrier_init)`, `DRD_(barrier_destroy)`, `DRD_(barrier_pre_wait)`, `DRD_(barrier_post_wait)`, `DRD_(barrier_stop_using_mem)`, and `DRD_(get_barrier_segment_creation_count)`. Parameters use `Addr`, `Word`, `Bool`, `DrdThreadId`, and `BarrierT`.

## Control Flow
The declared functions split barrier handling into pre and post phases around real pthread/GOMP calls. Pre-init and pre-wait update DRD state before the wrapped operation; post-wait uses the actual outcome to decide whether to create ordering.

## Dependencies
The header includes `drd_basics.h` for `DrdThreadId`, `drd_clientreq.h` for `BarrierT`, and Valgrind basics for `Addr`. It keeps implementation details out of callers by only exposing the opaque `barrier_info` name.

## Integration Points
`drd_clientreq.c` is the primary caller. `drd_main.c` reads the segment creation count for statistics and routes tracing options through `DRD_(barrier_set_trace)`. `drd_clientobj.h` defines the concrete `barrier_info` layout used by the implementation.

## Risks
Because this is an internal interface rather than a public ABI, mismatches between declared phases and request dispatch would silently weaken synchronization modeling. Callers must pass the correct `BarrierT` so POSIX and GOMP barriers are reported correctly.

## Test/Build Signals
Build signals are compile-time type checks across `drd_barrier.c`, `drd_clientreq.c`, and `drd_main.c`. Runtime signals are barrier trace messages and correct stats output for barrier-created segments.
