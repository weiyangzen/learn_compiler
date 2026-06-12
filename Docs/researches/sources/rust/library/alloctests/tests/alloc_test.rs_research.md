# Research: sources/rust/library/alloctests/tests/alloc_test.rs

## Purpose
Tests low-level allocation behavior and includes a small allocation benchmark. It directly exercises `alloc::alloc` APIs rather than higher-level containers.

## Important APIs/Data Structures
`allocate_zeroed` uses `Layout::from_size_align`, `alloc_zeroed`, `dealloc`, pointer reads, and assertions over zeroed bytes. `alloc_owned_small` is a `#[bench]` using `Box` allocation under `Bencher`.

## Control Flow
The test allocates a 1024-byte block with 1-byte alignment, verifies every byte is zero, and deallocates with the same layout. The benchmark repeatedly boxes a small value to measure owned heap allocation overhead.

## Dependencies
Imports `alloc::alloc::*`, `alloc::boxed::Box`, `test::Bencher`, and the `test` crate. It depends on unsafe allocator contracts for layout and deallocation symmetry.

## Integration Points
Runs inside the `alloctests` test crate and covers foundational allocator behavior that higher-level containers assume.

## Risks
Unsafe pointer reads and deallocation must match the allocation layout. Allocation failure is not explicitly handled in the test. The benchmark requires nightly bench support even though the main test is semantic.

## Test/Build Signals
Test success proves zeroed allocation returns readable zero bytes for the requested layout. Benchmark timing gives a small-box allocation signal. Build requires `allocator_api`/test harness features from the test root.
