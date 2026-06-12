# Research: sources/rust/library/std/src/sys/alloc/sgx.rs

## Purpose
Provides the Fortanix SGX `System` allocator using `dlmalloc` over the enclave heap and exports allocation symbols needed by libunwind.

## Important APIs/Data Structures
Defines a global `SpinMutex<dlmalloc::Dlmalloc<Sgx>>`, the `Sgx` dlmalloc allocator, `GlobalAlloc for System`, and no-mangle `__rust_c_alloc`/related C allocation entry points outside tests.

## Control Flow
The custom `Sgx` allocator hands dlmalloc the enclave heap base/size only once, guarded by an atomic init flag. `System` methods lock the spin mutex and call dlmalloc `malloc`, `calloc`, `free`, or `realloc`. Remap/release operations are unsupported and return failure.

## Dependencies
Depends on `dlmalloc`, SGX ABI memory helpers, `SpinMutex`, atomics, `Layout`, and `crate::alloc`.

## Integration Points
Selected for `all(target_vendor = "fortanix", target_env = "sgx")`. Exported symbols must stay synchronized with target pre-link args used by libunwind.

## Risks
The enclave heap is fixed and only initialized once. The spin mutex deliberately avoids enclave exits, so allocator contention can burn CPU. Symbol names are fragile ABI integration points.

## Test/Build Signals
Build signals include exported symbol attributes and test linkage attributes. Tests should verify single allocator instance behavior, allocation over the heap range, and libunwind symbol availability.
