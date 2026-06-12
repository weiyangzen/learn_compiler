# Research: sources/rust/library/std/src/sys/alloc/windows.rs

## Purpose
Implements the Windows `System` allocator on top of the process heap while preserving Rust layout alignment guarantees.

## Important APIs/Data Structures
Links `GetProcessHeap`, `HeapAlloc`, `HeapReAlloc`, and `HeapFree`. Defines `HEAP_ZERO_MEMORY`, `Header(*mut u8)`, helper `allocate`, and `GlobalAlloc for System` methods.

## Control Flow
For alignments at or below `MIN_ALIGN`, allocation returns the process heap pointer directly. For over-aligned layouts, it allocates extra space, computes an aligned interior pointer, and writes a `Header` immediately before it containing the original heap block. Deallocation reads the header for over-aligned pointers. Realloc uses `HeapReAlloc` only for normal alignments; over-aligned realloc uses `realloc_fallback`.

## Dependencies
Depends on Windows heap APIs via `windows_link`, `crate::sys::c`, `MaybeUninit`, `MIN_ALIGN`, and `realloc_fallback`.

## Integration Points
Selected by `sys/alloc/mod.rs` for Windows. Its header layout is validated by the adjacent unit test file.

## Risks
Over-aligned pointers do not point to the start of the heap block, so header correctness is critical. `GetProcessHeap` failure returns null on allocation but is assumed valid during deallocation of known allocated pointers.

## Test/Build Signals
`windows/tests.rs` asserts `Header` fits within `MIN_ALIGN`. Broader tests should exercise over-aligned alloc/dealloc, zeroed allocations, and realloc fallback.
