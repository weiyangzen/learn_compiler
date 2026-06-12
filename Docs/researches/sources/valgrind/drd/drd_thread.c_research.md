# Research: sources/valgrind/drd/drd_thread.c

## Purpose
`drd_thread.c` is the core thread-state and race-detection coordinator for DRD. It maps Valgrind/POSIX thread identities to DRD thread IDs, owns per-thread segment histories, updates vector clocks for fork/join/synchronization, maintains the current conflict set, and reports segment context for races.

## Important APIs/Data Structures
Global state includes `DRD_(g_threadinfo)`, `DRD_(g_drd_running_tid)`, `DRD_(g_conflict_set)`, and `DRD_(verify_conflict_set)`. Each `ThreadInfo` owns a segment list, Valgrind and POSIX IDs, stack bounds, thread name, detached/joinable flags, recording flags, pthread-create nesting, synchronization nesting, deletion sequence, and creator thread. Public APIs cover tracing options, segment-merge controls, thread lifecycle, ID conversion, join/cancel/create hooks, stack tracking, running-thread updates, synchronization nesting, segment creation/combination, memory-range cleanup, recording controls, conflict reporting, and statistics.

## Control Flow
`DRD_(thread_init)` allocates the fixed thread table. New threads are assigned DRD IDs in `thread_pre_create`, receive an initial segment copied from the creator's clock, and finish stack initialization in `thread_post_create`. Context switches call `thread_set_running_tid`, which recomputes the conflict set for the new running thread. Synchronization creates new segments and combines vector clocks through `thread_new_segment`, `thread_new_segment_and_combine_vc`, and `thread_combine_vc_join`. Segment histories are periodically compacted by discarding ordered segments and merging equivalent adjacent segments.

## Dependencies
This file depends on `drd_segment`, `drd_vc`, `pub_drd_bitmap`, synchronization modules, suppression, client-object cleanup, error reporting, Valgrind stack/thread/malloc/option APIs, and platform-specific thread behavior.

## Integration Points
Mutex, rwlock, semaphore, condition, barrier, and pthread intercept handling all call into this module to model ordering and manage thread lifetime. Instrumented memory accesses rely on `DRD_(g_conflict_set)` and the current segment established here. Heap/stack lifetime cleanup calls `thread_stop_using_mem` to clear stale memory-access bits from all live segments and the conflict set.

## Risks
Correctness depends on `DRD_(g_drd_running_tid)` staying in sync with Valgrind's running thread. Delayed deletion keeps joined thread histories around for a bounded join-list volume; tuning it too low or high affects memory use and reporting. Segment merging is complex and theoretically constrained; mistakes can create false positives or miss real races. Thread creation has platform-specific ignore behavior, especially on Solaris.

## Test/Build Signals
Tests should cover thread creation, join, detach, cancellation hooks, fork child cleanup, context switches, stack-bound updates, synchronization nesting, segment merging, conflict-set verification, and race report stack traces. Build signals include Valgrind thread constants, bitmap APIs, and platform conditional branches.
