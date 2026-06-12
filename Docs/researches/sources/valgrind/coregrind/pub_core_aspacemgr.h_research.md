# Research: sources/valgrind/coregrind/pub_core_aspacemgr.h

## Purpose
Declares the low-level address space manager responsible for Valgrind/client segment ownership, mappings, reservations, stack allocation, and synchronization with the kernel.

## Important APIs/Data Structures
Key APIs include `VG_(am_startup)`, validity queries, `MapRequest`, `VG_(am_get_advisory)`, mmap/munmap/mprotect notify functions, client and Valgrind mapping helpers, reservation growth, relocation, `VgStack`, and platform-specific changed segment helpers.

## Control Flow
Startup builds the segment model from the live process. Syscall wrappers query for advisory placement, perform kernel operations, then notify the manager so segment state and translation discard decisions stay coherent.

## Dependencies
Intentionally minimal: includes `pub_tool_aspacemgr.h`; comments state low-level implementation should depend essentially only on debug logging.

## Integration Points
Memory allocation, loader setup, syscall wrapping, stack management, translation invalidation, and debuginfo notifications depend on accurate segment ownership and permissions.

## Risks
Calling `VG_(am_do_mmap_NO_NOTIFY)` can desynchronize Valgrind from the kernel. Many APIs require page alignment, non-overlap, and correct ownership classification. Discard flags must be honored or stale translations may execute.

## Test/Build Signals
Build checks platform guards and `NSegment` types. Runtime signals include `/proc/self/maps` sync checks, mmap/mremap/munmap stress, stack guard behavior, and translation discard correctness after mapping changes.
