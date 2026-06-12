# Research: sources/rust/library/alloctests/tests/heap.rs

## Purpose
Tests over-aligned allocation requests through both the system allocator and the global allocator wrapper.

## Important APIs/Data Structures
Uses `std::alloc::{Allocator, Global, Layout, System}` and helper `check_overalign_requests<T: Allocator>`. It calls allocator APIs with high-alignment layouts.

## Control Flow
Each test selects an allocator, delegates to `check_overalign_requests`, allocates with an over-aligned layout, validates the returned pointer alignment, and deallocates through the same allocator.

## Dependencies
Depends on the unstable allocator API and standard allocator implementations `System` and `Global`.

## Integration Points
Provides low-level allocator contract coverage for alignment guarantees that boxes and collections depend on indirectly.

## Risks
Unsafe allocation/deallocation symmetry must be preserved. Platform allocator behavior can differ, especially for very high alignments. Allocation failure handling must remain consistent with the tested contract.

## Test/Build Signals
Assertions on pointer alignment and successful deallocation are the main test signals. Build requires allocator API feature gates.
