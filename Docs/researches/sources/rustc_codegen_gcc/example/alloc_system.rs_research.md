# Research: sources/rustc_codegen_gcc/example/alloc_system.rs

## Purpose
This example crate implements a minimal `System` global allocator for no-std allocation tests, adapted from platform allocator logic.

## Important APIs/Data Structures
`System` implements `core::alloc::GlobalAlloc` in platform-specific modules. `MIN_ALIGN` is selected by target architecture. Unix/Redox paths bind libc `malloc`, `realloc`, `calloc`, `free`, and `posix_memalign`; Windows paths bind heap APIs and use a `Header` to recover original aligned allocations. `realloc_fallback` allocates, copies, and frees when platform realloc cannot preserve alignment.

## Control Flow
Allocation uses the fast platform allocator when requested alignment is small enough; otherwise it calls an aligned allocation path. Zeroed allocation uses `calloc` or manual zeroing. Reallocation uses native realloc for simple layouts and fallback copy for aligned layouts. Deallocation forwards to the platform free API, with Windows undoing header-based alignment.

## Dependencies
It depends on `core::alloc`, libc or Windows heap APIs, target architecture cfgs, and nightly `allocator_api`/`rustc_private` features.

## Integration Points
`alloc_example.rs` imports this crate as `alloc_system` and installs `System` as the global allocator. `test.rs` builds it during `std_tests`, optionally with `--cfg feature="master"` when using GCC master branch features.

## Risks
The allocator is an example/regression support crate, not a complete replacement for std's allocator implementation. Alignment cfgs must match target ABI guarantees. Some Unix code references `memalign` in cfg branches even though the displayed libc module only declares common allocation functions, so platform coverage depends on cfg combinations.

## Test/Build Signals
Successful compilation as a library and execution of `alloc_example` demonstrate that basic `Box` allocation, deallocation, and libc linkage work for the backend.
