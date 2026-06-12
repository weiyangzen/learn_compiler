# Research: sources/rust/src/tools/miri/src/concurrency/genmc/global_allocations.rs

## Purpose
This file assigns deterministic addresses to global allocations in GenMC mode. Miri discovers globals dynamically, but GenMC requires stable global addresses across all explored executions.

## Important APIs/data structures
`GlobalAllocationHandler` wraps an `RwLock<GlobalStateInner>`. `GlobalStateInner` stores a map from `AllocId` to base address, an `AddressGenerator`, and a deterministic `StdRng`. The extension trait method `get_global_allocation_address` returns a cached address or allocates a new one.

## Control flow
`GlobalAllocationHandler::new` validates the GenMC global address mask and initializes an address generator over the global address range. `get_global_allocation_address` first checks under a read lock; if absent, it drops the read lock, acquires a write lock, and calls `global_allocate_addr`. The write-side function rechecks the map to handle races between lock modes, generates an aligned address, caches it, and returns it.

## Dependencies
The file depends on `genmc_sys` global address mask APIs, `AddressGenerator`, allocation metadata from `rustc_const_eval`, `FxHashMap`, `RwLock`, and deterministic `rand::StdRng`.

## Integration points
`GenmcCtx::handle_alloc` delegates global-memory allocation to this handler. The handler is stored in GenMC global state shared across all executions of a verification or estimation run, ensuring consistent addresses even if globals are encountered in different orders.

## Risks
The implementation currently asserts 64-bit-style address availability and will panic if the target maximum address is below the GenMC global mask. Poisoned locks are unwrapped. Determinism depends on stable `AllocId` values for globals and the fixed RNG seed.

## Test/build signals
GenMC allocation tests should verify repeated calls for the same `AllocId` return the same address, different globals get aligned distinct addresses in the global range, and non-64-bit or invalid mask cases fail early. Build signals require the `genmc_sys` constants to match runtime expectations.
