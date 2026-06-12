# Research: sources/rust/library/alloc/src/alloc.rs

## Purpose
This file implements the public global allocation API and the `Global` allocator type for the `alloc` crate. It forwards allocation calls to compiler-generated allocator shims or const-eval allocation intrinsics, and exposes OOM handling.

## Important APIs and Data Structures
The file re-exports `core::alloc::*`, defines `Global`, and provides stable free functions `alloc`, `dealloc`, `realloc`, `alloc_zeroed`, and `handle_alloc_error`. Internal extern symbols include `__rust_alloc`, `__rust_dealloc`, `__rust_realloc`, `__rust_alloc_zeroed`, `__rust_no_alloc_shim_is_unstable_v2`, and, when OOM handling is enabled, `__rust_alloc_error_handler`.

`Global` implements the unstable `Allocator` trait with `allocate`, `allocate_zeroed`, `deallocate`, `grow`, `grow_zeroed`, and `shrink`. It has runtime helpers, const-eval helpers, and `const_eval_select` dispatch wrappers.

## Control Flow
Free allocation functions call the shim symbols with layout size and alignment; allocation functions first call the no-alloc-shim guard. `Global::alloc_impl_runtime` handles zero-sized allocations with dangling slice pointers and nonzero allocations through `alloc` or `alloc_zeroed`. Runtime grow/shrink use `realloc` when alignment is unchanged, otherwise allocate-copy-deallocate. Zero-size transitions use dangling pointers or deallocation.

Const allocation paths use `core::intrinsics::const_allocate` and `const_deallocate`. `handle_alloc_error` selects a const panic path or runtime `__rust_alloc_error_handler`, except immediate-abort panic uses the const path.

## Dependencies
The file depends on `core::alloc` traits/types, `Alignment`, `NonNull`, pointer copying, comparisons, hints, and compiler intrinsics. It depends on compiler-generated lang/runtime symbols and cfgs such as `no_global_oom_handling`, `miri`, and panic strategy.

## Integration Points
`Box`, `Vec`, collections, and other heap-using APIs call these allocation functions or use `Global` through the `Allocator` trait. `std` supplies default allocator and OOM symbols when no user allocator/handler is provided. Const heap support integrates with const evaluation through unstable intrinsics.

## Risks
This file is unsafe and ABI-sensitive. Layout size/alignment must match allocation/deallocation exactly. The grow/shrink paths rely on caller safety contracts and use unchecked hints after debug assertions. Missing or incorrect allocator shims can cause link or runtime failures. OOM behavior differs by `std`, no-std, const evaluation, and panic strategy.

## Test and Build Signals
Tests should cover zero-sized layouts, allocation failure handling, grow/shrink with same and different alignments, zeroed allocation, Miri alias/backtrace behavior, and const heap operations. Build signals include linking allocator shims and compiling under `no_global_oom_handling` and immediate-abort configurations.
