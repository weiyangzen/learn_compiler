# Research: sources/rust/library/std/src/alloc.rs

## Purpose
This module exposes standard memory allocation APIs, defines the `System` allocator wrapper, handles allocation error hooks, and provides default allocator ABI symbols for std builds.

## Important APIs/Data Structures
The module re-exports `alloc_crate::alloc::*`, defines `pub struct System`, implements unstable `Allocator` for `System`, and stores the global allocation-error hook in `static HOOK: AtomicPtr<()>`. It also defines `rust_oom` as the `#[alloc_error_handler]` and `__default_lib_allocator` symbols such as `__rdl_alloc`, `__rdl_dealloc`, `__rdl_realloc`, and `__rdl_alloc_zeroed`.

## Control Flow
`System::alloc_impl` handles zero-sized layouts with dangling slices and otherwise forwards to `GlobalAlloc`. `grow_impl` and `shrink` either call `realloc` when alignment matches or allocate/copy/deallocate when it does not. Allocation failure invokes `rust_oom`, which loads a custom hook or `default_alloc_error_hook`, prints an OOM message/backtrace note when possible, then aborts.

## Dependencies
The module depends on `core` atomics, pointers, `NonNull`, `Layout`, `GlobalAlloc`, `Allocator`, and platform-specific `GlobalAlloc for System` implementations in `crate::sys::*::alloc`. It also integrates with panic/backtrace/stdio modules for OOM reporting.

## Integration Points
`std::alloc` is the stable public entry point for allocation APIs. The default allocator symbols are consumed by the compiler allocator ABI when no `#[global_allocator]` is supplied. `rust_oom` bridges `alloc` allocation failure into std's process abort behavior.

## Risks
Allocator methods are unsafe-contract heavy: layout size/alignment and pointer provenance must be correct. The hook is a process-global function pointer stored via transmute, so calling convention and synchronization must remain exact. OOM reporting must avoid recursive allocation failures and deadlocks.

## Test/Build Signals
Signals include std allocation tests, bootstrap builds, Miri/allocator tests, and link presence of `__rdl_*` symbols. The code has compile-time cfg exclusions for tests around `rust_oom`.
