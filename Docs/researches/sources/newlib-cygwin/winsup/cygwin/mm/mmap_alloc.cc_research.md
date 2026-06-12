# Research: sources/newlib-cygwin/winsup/cygwin/mm/mmap_alloc.cc

## Purpose

`mmap_alloc.cc` provides the fallback virtual-address selector used by `mmap.cc` on Windows versions without the extended memory APIs that can constrain top-down mappings to Cygwin's mmap storage range. It does not allocate memory itself; it finds a suitable free address region for a later mapping call.

## Important APIs and Data Structures

- `mmap_allocator::alloc(PVOID in_addr, SIZE_T in_size, bool fixed)` is the only implemented method.
- The global `mmap_allocator mmap_alloc` is inherited by forked children.
- It uses `mmap_current_low`, `MMAP_STORAGE_LOW`, and `MMAP_STORAGE_HIGH` from Cygwin memory layout state to walk the dedicated mmap address range.
- `MEMORY_BASIC_INFORMATION` from `VirtualQuery` provides region state, size, and allocation base.

## Control Flow

The allocator rounds the requested size up to the Windows allocation granularity. If the caller supplied an address, it first checks whether that address is a free region large enough for the request. If the address is unsuitable and `fixed` is true, it returns `NULL`.

For non-fixed searches, it starts below `mmap_current_low` and walks downward. If it crosses `MMAP_STORAGE_LOW`, it wraps to `MMAP_STORAGE_HIGH - size` and marks that a full wrap has occurred. Each `VirtualQuery` result either accepts a large enough `MEM_FREE` region, skips downward by the missing size when the free region is too small, or skips below the allocation base of an occupied region. The loop stops after a full pass through the range.

## Dependencies

This file depends on `winsup.h`, `mmap_alloc.h`, `<sys/param.h>`, `VirtualQuery`, `wincap.allocation_granularity()`, and memory-layout globals/macros provided elsewhere in Cygwin.

## Integration Points

- `mmap.cc` calls `mmap_alloc.alloc` before `mmap_worker` when `wincap.has_extended_mem_api()` is false.
- The returned address is only a candidate; the real map is created later by `NtMapViewOfSection` or `VirtualAlloc`.
- `mmap_current_low` acts as the cursor for subsequent calls and is updated only when a suitable free region is found.

## Risks

- Address-space state can change between candidate discovery and actual mapping, so callers must still handle mapping failure.
- The search is intentionally simple and can become slow or fragmented on heavily mapped processes.
- The fallback allocator only exists for older Windows behavior, so regressions may be missed if tests run only on modern systems with `VirtualAlloc2`/`NtMapViewOfSectionEx`.
- Incorrect wrap logic could starve lower regions or repeatedly retry the same unsuitable addresses.

## Test and Build Signals

- Build signals are limited: this file should compile when the memory-layout constants and `mmap_allocator` declaration match `mmap_alloc.h`.
- Runtime signals require old-API mode or a forced capability override to verify fixed-address rejection, address hint acceptance, wraparound behavior, and successful mapping after candidate selection.
