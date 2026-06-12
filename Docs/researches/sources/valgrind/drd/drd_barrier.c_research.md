# Research: sources/valgrind/drd/drd_barrier.c

## Purpose
`drd_barrier.c` models POSIX and GOMP barrier synchronization for DRD. It tracks barrier initialization, destruction, pre-wait and post-wait phases, detects misuse, and creates happens-before ordering by combining vector clocks from participating threads.

## Important APIs/Data Structures
Public functions include `DRD_(barrier_init)`, `DRD_(barrier_destroy)`, `DRD_(barrier_pre_wait)`, `DRD_(barrier_post_wait)`, `DRD_(barrier_stop_using_mem)`, `DRD_(barrier_set_trace)`, and `DRD_(get_barrier_segment_creation_count)`. The main structures are `struct barrier_info` from `drd_clientobj.h` and the local `struct barrier_thread_info`, which stores a DRD thread ID, the pre-wait segment, post-wait segment, wait call context, and a finished-thread flag.

## Control Flow
Initialization obtains or creates a `ClientBarrier` object and records barrier type and participant count. `barrier_pre_wait()` records the thread's latest segment and wait call context, then advances a pre-iteration counter when enough participants arrive. `barrier_post_wait()` creates a new segment, merges other participants' saved vector clocks into the current thread, updates the conflict set, and advances a post-iteration counter. Destruction removes the client object and reports active-waiter or wait-destroy ordering errors.

## Dependencies
The file depends on the shared client-object registry, error reporting, suppression helpers, Valgrind OSets, thread state, segment references, and vector-clock operations. It relies on `BarrierT` from `drd_clientreq.h`.

## Integration Points
`drd_clientreq.c` calls this module for barrier pre/post client requests emitted by intercept wrappers. `drd_error.c` formats `BarrierErrInfo`, including conflicting wait call contexts. `drd_clientobj.c` invokes barrier cleanup and thread deletion callbacks.

## Risks
The implementation keeps two OSets indexed by iteration parity; incorrect pre/post iteration handling can mix adjacent barrier rounds. Destroying a barrier while waiters are active or without synchronization is explicitly reported. The GOMP special case warns when wait interception occurs without init interception.

## Test/Build Signals
Useful signals include `--trace-barrier=yes`, barrier error reports, and the barrier segment creation counter printed from `drd_main.c` statistics. Assertions validate barrier type, counts, OSet keys, and segment availability.
