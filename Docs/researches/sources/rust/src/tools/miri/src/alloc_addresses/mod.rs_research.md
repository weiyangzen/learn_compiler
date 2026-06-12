# Research: sources/rust/src/tools/miri/src/alloc_addresses/mod.rs

## Purpose

This module owns Miri's absolute address/provenance mapping. It assigns base addresses to allocations, resolves integer-derived wildcard pointers back to exposed allocations, handles native-lib and GenMC address modes, and returns freed addresses to the reuse pool.

## Important APIs/Data Structures

- `ProvenanceMode` controls int-to-pointer behavior: `Default`, `Permissive`, or `Strict`.
- `GlobalStateInner` stores `int_to_ptr_map`, `base_addr`, exposed allocations, provenance mode, optional `(AddressGenerator, ReusePool)`, and native-lib prepared global bytes.
- `addr_from_alloc_id` maps `AllocId` to absolute base address and caches it.
- `alloc_id_from_addr` searches sorted address ranges for exposed allocations.
- `ptr_from_addr_cast`, `adjust_alloc_root_pointer`, `ptr_get_alloc`, and `expose_provenance` implement pointer/int conversion behavior.
- `MiriMachine::free_alloc_id` updates maps and feeds `ReusePool`.

## Control Flow

`GlobalStateInner::new` enables local address generation only when not using native-lib or GenMC. Address lookup first checks the cache. Uncached addresses are assigned by special case for `TypeId`, delegated to GenMC in GenMC mode, derived from real host memory in native-lib mode, or generated/reused locally. New nonzero addresses are inserted into the sorted inverse map. On pointer-to-int exposure, allocations are marked exposed unless strict mode or dead. Wildcard pointer use performs a late address lookup. Freeing removes the allocation from `int_to_ptr_map` and `exposed`, keeps `base_addr` for diagnostics/old concrete pointers, and optionally stores the address for reuse.

## Dependencies

The module depends on `AddressGenerator`, `ReusePool`, `MiriAllocBytes`, Miri machine/interpreter traits, rustc allocation/provenance types, `FxHashMap/FxHashSet`, data-race vector clocks, and optional GenMC/native-lib subsystems.

## Integration Points

Memory access paths call `ptr_get_alloc` to determine allocation and offset. Global allocation loading calls `get_global_alloc_bytes`. Native-lib mode depends on real host addresses for FFI visibility. GenMC mode delegates allocation address stability to GenMC. Borrow tracking is notified when concrete provenance is exposed.

## Risks

The sorted `int_to_ptr_map` must stay consistent with live allocations and `base_addr`. Strict provenance changes control flow by making int-to-pointer casts terminate. Native-lib global preallocation must be consumed exactly once with the expected size/alignment. GenMC mode intentionally avoids address reuse and keeps dead allocations mapped for cross-execution stability, so ordinary cleanup assumptions differ.

## Test/Build Signals

Signals include Miri tests for int-to-pointer casts, exposed provenance warnings/errors, native-lib FFI memory, GenMC allocation handling, address reuse flags, deallocation behavior, and pointer diagnostics after free.
