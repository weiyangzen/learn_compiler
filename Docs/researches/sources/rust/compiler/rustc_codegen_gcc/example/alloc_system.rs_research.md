# Research: sources/rust/compiler/rustc_codegen_gcc/example/alloc_system.rs

## Purpose

`alloc_system.rs` provides a small no-std `GlobalAlloc` implementation backed by platform allocation APIs. It is used by allocation examples to test allocator behavior without depending on the standard library allocator implementation.

## Important APIs and Data Structures

- `System` is the exported allocator type.
- `MIN_ALIGN` encodes the minimum platform allocation alignment.
- `realloc_fallback` implements allocate-copy-free reallocation when platform realloc cannot preserve requested alignment.
- Unix/redox `platform` binds `malloc`, `realloc`, `calloc`, `free`, and `posix_memalign`.
- Windows `platform` binds process heap functions and stores original allocation pointers in a `Header` for over-aligned allocations.

## Control Flow

For low-alignment allocations, Unix-like targets call `malloc`, `calloc`, and `realloc` directly. Higher-alignment allocations call `posix_memalign` or platform-specific aligned allocation fallback. Windows uses `HeapAlloc` and manual pointer alignment for over-aligned layouts. Reallocation uses native realloc only when alignment constraints allow it, otherwise it copies to a new allocation and frees the old one.

## Dependencies

The file depends on `core::alloc::{GlobalAlloc, Layout}`, platform libc or Windows heap APIs, target architecture cfgs, and nightly `allocator_api`/`rustc_private` features.

## Integration Points

`alloc_example.rs` imports `System` as its global allocator. The test runner first compiles this file as a library before building allocation examples.

## Risks

The Android/hermit/redox/solaris branch references `memalign`, but the local libc binding shown in this file declares only selected functions, so cfg coverage matters. Manual Windows alignment stores metadata immediately before the aligned pointer and must keep enough headroom. Unsafe allocation APIs trust valid `Layout` input and correct deallocation pairing.

## Test and Build Signals

Signals include successful library compilation for the target, successful linked allocation examples, correct heap allocation/free behavior under native execution, and no crashes when exercising boxed allocations or realloc paths.
