# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/mmap_alloc.h

## Purpose

`mmap_alloc.h` declares Cygwin's mmap address allocator. It keeps track of the current low-water mark for mappings and exposes an allocation method that chooses virtual addresses inside the mmap arena defined by `memory_layout.h`.

The allocator supports Cygwin's strategy of growing mmap allocations downward from the high end of a reserved mmap address range.

## Important APIs/Data Structures

The class is:

```c++
class mmap_allocator
{
  caddr_t mmap_current_low;

public:
  mmap_allocator () : mmap_current_low ((caddr_t) MMAP_STORAGE_HIGH) {}

  PVOID alloc (PVOID in_addr, SIZE_T in_size, bool fixed);
};

extern mmap_allocator mmap_alloc;
```

`mmap_current_low` tracks the next downward allocation point. The constructor initializes it to `MMAP_STORAGE_HIGH`.

`alloc()` accepts an optional input address, a size, and a `fixed` flag. The return type is a Windows pointer (`PVOID`), matching low-level virtual memory APIs.

## Control Flow

The header declares but does not implement allocation. The intended flow is:

1. The global `mmap_alloc` object is constructed with `mmap_current_low` at `MMAP_STORAGE_HIGH`.
2. A mapping request calls `alloc(in_addr, in_size, fixed)`.
3. If `fixed` is true, implementation likely validates or reserves the requested address.
4. If `fixed` is false, implementation likely chooses space below the current low-water mark and updates `mmap_current_low`.
5. Allocation must stay inside `MMAP_STORAGE_LOW` and `MMAP_STORAGE_HIGH`.

## Dependencies

The header includes `memory_layout.h` for `MMAP_STORAGE_HIGH`. It depends on `caddr_t`, `PVOID`, and `SIZE_T` being declared by prior includes.

The implementation necessarily depends on Windows virtual memory reservation APIs and Cygwin mmap semantics, but those are not included here.

## Integration Points

The declared global `mmap_alloc` integrates with Cygwin's `mmap` implementation and any code that needs to select suitable mapping addresses.

It also integrates directly with the fixed memory layout: the allocator must coordinate with heap growth, DLL arenas, shared regions, and user-requested fixed mappings so address ranges do not overlap.

## Risks

Address-space collision is the central risk. The allocator must avoid collisions with the user heap growing upward and with already-reserved mappings growing downward.

Thread safety is not visible. Concurrent mmap calls require serialization around `mmap_current_low` and around the actual virtual memory reservation.

Fixed mappings can fragment or bypass the low-water strategy. The implementation must handle alignment, size rounding, existing mappings, and out-of-range fixed addresses.

The header has no include guard. Multiple inclusion in one translation unit is harmless for the class only if the surrounding include path avoids redefinition, but repeated direct inclusion can produce errors.

## Test/Build Signals

Build validation should confirm users include the needed type definitions before this header.

Runtime tests should allocate anonymous and file-backed mappings of varied sizes, fixed and non-fixed mappings, boundary-adjacent mappings near `MMAP_STORAGE_HIGH` and `MMAP_STORAGE_LOW`, concurrent mappings, unmap/remap cycles, and failure paths for invalid fixed addresses or oversized requests.
