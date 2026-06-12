# Research: sources/rust/library/std/src/sys/alloc/mod.rs

## Purpose
Selects the platform allocation backend for `std::alloc::System` and defines common allocator helpers shared by backends.

## Important APIs/Data Structures
Defines `MIN_ALIGN`, the target-specific minimum alignment used for fast paths, and unsafe `realloc_fallback`, which allocates a new block, copies the smaller old/new size, and deallocates the old block. A `cfg_select!` includes exactly one platform module such as `unix`, `windows`, `wasm`, `sgx`, or `zkvm`.

## Control Flow
Compilation computes `MIN_ALIGN` from target architecture and OS. Platform cfgs then include the backend implementing `GlobalAlloc for System`. `realloc_fallback` is called by backends that cannot safely use native realloc for over-aligned layouts.

## Dependencies
Depends on `crate::alloc::{GlobalAlloc, Layout, System}` and `crate::ptr`. Backend modules depend on libc, OS runtimes, or dlmalloc depending on target.

## Integration Points
This is the central dispatch point for all `System` allocator implementations in `std::sys::alloc`. The chosen module supplies the actual global allocation behavior for `std` on that target.

## Risks
`MIN_ALIGN` must be correct for each architecture or fast paths can return insufficiently aligned memory. `realloc_fallback` must preserve `GlobalAlloc::realloc` validity and copy bounds.

## Test/Build Signals
Build validation is primarily cfg coverage: every supported target must match one backend or intentionally fail to compile. Backend tests, such as the Windows header test, indirectly validate helper assumptions.
