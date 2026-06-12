# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/memory_layout.h

## Purpose

`memory_layout.h` documents and defines fixed virtual-address regions that are important to Cygwin processes. The header centralizes base addresses for executables, the Cygwin DLL, shared regions, DLL arenas, thread stacks, the cygheap, user heap, and mmap storage.

The constants are part of Cygwin's process ABI and loader/runtime coordination.

## Important APIs/Data Structures

The file defines address-range macros:

- `EXECUTABLE_ADDRESS`, default image location for non-dynamicbase executables.
- `CYGWIN_DLL_ADDRESS`, fixed DLL address to keep free when ASLR is involved.
- `SHARED_REGIONS_ADDRESS_LOW/HIGH`, Cygwin-specific shared memory region.
- `REBASED_DLL_STORAGE_LOW/HIGH`, legacy rebased DLL arena.
- `AUTOBASED_DLL_STORAGE_LOW/HIGH`, linker-selected default DLL arena.
- `THREAD_STORAGE_LOW/HIGH`, thread stack storage.
- `CYGHEAP_STORAGE_LOW/INITIAL/HIGH`, Cygwin heap range and initial commit end.
- `USERHEAP_START`, beginning of the user heap.
- `MMAP_STORAGE_LOW/HIGH`, mmap arena bounds.
- `DEFAULT_GUARD_PAGE_COUNT`, default thread stack guard-page count.

All address constants are unsigned long literals with fixed hex values.

## Control Flow

There is no executable control flow. Runtime code uses these macros as constants when reserving address ranges, choosing mapping bases, laying out process-local heaps, allocating thread stacks, or validating that a requested address is inside an allowed arena.

The intended flow for mmap allocation is especially clear from the comments: the user heap grows upward from `USERHEAP_START`, while mmap allocations grow downward from `MMAP_STORAGE_HIGH`.

## Dependencies

The header has no includes and no guard. It depends on target assumptions outside the file:

- A 64-bit address space large enough for the specified ranges.
- Cygwin linker and loader behavior that honors these regions.
- PE/COFF `dynamicbase` behavior for executable and DLL loading.

The constants are meaningful only in the Cygwin process model.

## Integration Points

This header integrates with the linker, loader, heap management, mmap allocation, cygheap setup, thread stack allocation, and shared memory setup.

`mmap_alloc.h` directly includes this file and initializes its allocator from `MMAP_STORAGE_HIGH`. Other runtime components can use the same constants to avoid overlapping fixed arenas.

## Risks

These values are compatibility-sensitive. Moving an arena can break assumptions in existing binaries, shared memory compatibility, loader behavior, or fork/exec address-space replication.

The comments explicitly mention backward compatibility for rebased DLL storage and keeping the Cygwin DLL area free when `dynamicbase` is accidentally absent. Those constraints make casual changes unsafe.

The header lacks an include guard, so duplicate macro definitions are possible if another file defines the same names first.

Address constants assume an address-space layout that may not apply to other architectures or future Windows memory-management behavior.

## Test/Build Signals

Build validation should confirm all users compile with these constants fitting pointer-sized arithmetic on supported targets.

Runtime validation should cover process startup, DLL loading, fork/exec behavior, cygheap initialization, thread creation with guard pages, and mmap allocation near arena boundaries. Linker or image-layout tests should confirm fixed-base executable and DLL expectations remain aligned with these constants.
