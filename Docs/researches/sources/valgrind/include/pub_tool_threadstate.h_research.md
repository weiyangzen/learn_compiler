# Research: sources/valgrind/include/pub_tool_threadstate.h

## Purpose

`pub_tool_threadstate.h` exposes minimal thread-state identifiers to tools: the number of thread slots, the invalid thread id, and a way to query the currently running thread from generated code.

## Important APIs and Data Structures

`VG_N_THREADS` is the exported maximum/count of Valgrind thread slots. `VG_INVALID_THREADID` is defined as `0`. `VG_(get_running_tid)` returns the current `ThreadId`.

## Control Flow

The header itself has no runtime flow. Generated-code callbacks and tool callbacks call `VG_(get_running_tid)` when a `ThreadId` is not otherwise passed by the core. Thread ids are indexes into the core thread array as defined by the basics header.

## Dependencies

It includes `pub_tool_basics.h` for `ThreadId` and `UInt`. It depends on the core scheduler/thread-state implementation for the returned current thread.

## Integration Points

Stack tracking callbacks, generated instrumentation helper calls, error recording, and memory-access callbacks use the current thread id to attribute events to the correct client thread.

## Risks

`VG_INVALID_THREADID` is a sentinel and must not be used as a live slot. Some callbacks receive a `ThreadId` explicitly, while generated-code paths may require `VG_(get_running_tid)`; mixing those contexts can misattribute events.

## Test and Build Signals

Signals include multi-threaded tool tests that confirm event attribution, invalid-thread guard tests, and scheduler tests where generated-code callbacks query the running tid.
