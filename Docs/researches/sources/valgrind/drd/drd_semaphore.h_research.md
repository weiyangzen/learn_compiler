# Research: sources/valgrind/drd/drd_semaphore.h

## Purpose
`drd_semaphore.h` declares the semaphore modeling API for DRD client-request handlers.

## Important APIs/Data Structures
The header forward-declares `struct semaphore_info` and exposes init/destroy/open/close plus pre/post wait and post operations. It also declares `DRD_(semaphore_set_trace)` and `DRD_(get_semaphore_segment_creation_count)`.

## Control Flow
Interceptors call `semaphore_pre_wait` before the real wait, `semaphore_post_wait` after the result is known, `semaphore_pre_post` before `sem_post`, and `semaphore_post_post` after `sem_post`. Lifecycle calls bracket real initialization/open and destruction/close.

## Dependencies
The header includes `drd_thread.h` for `DrdThreadId` and `pub_tool_basics.h` for Valgrind address and integer types.

## Integration Points
Pthread/Solaris semaphore intercepts map platform APIs to this interface. The implementation stores client semaphore state in the general `DrdClientobj` registry.

## Risks
The interface accepts a `waited`/success flag from wrappers; incorrect flags cause missing or spurious synchronization edges. Callers must pass the current DRD thread ID for waits/posts that affect vector clocks.

## Test/Build Signals
Compilation verifies the thread/address types. Runtime tests should cover every wrapper variant that maps to this API: init, open, close, destroy, wait, trywait, timedwait, and post.
