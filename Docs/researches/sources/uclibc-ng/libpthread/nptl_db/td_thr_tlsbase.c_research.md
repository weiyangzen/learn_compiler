# Research: sources/uclibc-ng/libpthread/nptl_db/td_thr_tlsbase.c

## Purpose

`td_thr_tlsbase.c` locates a thread's TLS block base for a module ID.

## Important APIs/Data Structures

The exported API is `td_thr_tlsbase(const td_thrhandle_t *, unsigned long modid, psaddr_t *base)`. It reads `pthread.dtvp`, `dtv.dtv[modid]`, and `dtv_t.pointer.val`.

## Control Flow

The function rejects module IDs below one, resolves a fake initial-thread handle to a real descriptor when possible, fetches the DTV pointer, locates the module slot, reads the TLS pointer, returns `TD_TLSDEFER` for lazy/unallocated slots with low bit set, and otherwise stores the base.

## Dependencies

The implementation depends on `thread_dbP.h`, the public `thread_db.h` types, `proc_service.h` callbacks, descriptor data generated from `structs.def`, and `LOG` tracing controlled by `__td_debug`.

## Integration Points

`td_thr_tlsbase` is part of the exported libthread_db debugger ABI. It is called by debugger thread support code after `td_ta_new` has created a valid thread agent and uses cached descriptors in `td_thragent_t`.

## Risks

The fake initial-thread fallback can return bogus data if the thread register is still uninitialized. DTV layout and lazy allocation markers are ABI-sensitive.

## Test/Build Signals

Tests should query allocated and unallocated TLS modules, fake initial-thread handles, and invalid module IDs.
