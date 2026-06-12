# Research: sources/rust/src/tools/miri/src/concurrency/genmc/helper.rs

## Purpose
This file contains conversion helpers between Miri concepts and GenMC concepts: scalar values, pointer provenance, memory orderings, and atomic RMW operations.

## Important APIs/data structures
`MAX_ACCESS_SIZE` is the current GenMC atomic access-size limit of 8 bytes. `scalar_to_genmc_scalar` converts Miri `Scalar` values to `GenmcScalar`, carrying pointer base address provenance when needed. `genmc_scalar_to_scalar` reverses the conversion. Ordering conversion methods map Miri atomic ordering enums to `genmc_sys::MemOrdering`. `maybe_upgrade_compare_exchange_success_orderings` compensates for GenMC's current failure-ordering limitation. `to_genmc_rmw_op` maps Miri atomic operations to GenMC `RMWBinOp`.

## Control flow
Integer scalars are truncated into `u64` GenMC values. Pointer scalars reject wildcard provenance, recover the allocation ID and base address, and record the base-address-to-alloc-ID mapping in the current GenMC execution state. When converting back, a nonzero provenance field is treated as a pointer base address and resolved through that map. Compare-exchange orderings are upgraded so GenMC's effective behavior is at least as strong as Miri's failure ordering.

## Dependencies
The file depends on `genmc_sys::{MemOrdering, RMWBinOp}`, Miri scalar/provenance APIs, allocation-address lookup, MIR atomic RMW definitions, and Rust MIR binary operation names.

## Integration points
All GenMC atomic load/store/RMW/CAS paths call these helpers before or after invoking the C++ shim. Pointer conversion also keeps allocations alive by populating `genmc_shared_allocs_map`, later visited by `GenmcCtx::visit_provenance`.

## Risks
Only values fitting GenMC's current scalar model are supported; `u128` is not supported. Wildcard provenance is explicitly unsupported. Borrow tracking tags are lost when reconstructing pointers, which is why GenMC mode disables borrow tracking. Compare-exchange ordering upgrades reduce the set of executions explored.

## Test/build signals
Tests should cover integer truncation by size, pointer round trips within one execution, rejection of wildcard provenance, ordering mappings, compare-exchange upgrade cases, and every supported RMW operation. GenMC integration tests exercise these helpers indirectly through atomic operations.
