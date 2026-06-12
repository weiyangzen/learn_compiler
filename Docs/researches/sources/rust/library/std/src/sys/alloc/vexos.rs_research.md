# Research: sources/rust/library/std/src/sys/alloc/vexos.rs

## Purpose
Implements `System` allocation for VEXos using `dlmalloc` over a fixed linker-defined heap region.

## Important APIs/Data Structures
Defines linker symbols `__heap_start` and `__heap_end`, a static mutable `DLMALLOC`, a `Vexos` dlmalloc allocator, and `GlobalAlloc for System` methods for allocate, zeroed allocate, deallocate, and reallocate.

## Control Flow
On first dlmalloc system allocation, `Vexos::alloc` returns the fixed heap span from linker symbols. Later heap growth requests return null. `System` calls dlmalloc directly without a lock because the target is described as single-threaded.

## Dependencies
Depends on `dlmalloc`, VEXos linker script symbols, `AtomicBool`, and Rust allocation traits.

## Integration Points
Selected by `sys/alloc/mod.rs` for `target_os = "vexos"`. It assumes user memory is fixed and VEXos does not provide allocator growth.

## Risks
The static mutable allocator is safe only under the single-threaded target assumption. Incorrect linker heap symbols would corrupt allocation bounds. Heap cannot grow after initial region handoff.

## Test/Build Signals
Build requires linker symbols. Runtime tests should validate allocations within the heap range and behavior at exhaustion.
