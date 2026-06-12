# Research: sources/llvm-project/offload/libomptarget/OpenMP/Mapping.cpp

## Purpose
This file implements host-to-target pointer mapping operations for OpenMP/OpenACC-style target data management. It handles mapping-table dumps, explicit pointer association/disassociation, lookup of existing mappings, creation of new device allocations, reference-count updates, unified-shared-memory behavior, event ordering for atomic transfers, and deletion of target entries.

## Important APIs/Data Structures
- `dumpTargetPointerMappings` prints the mapping table for a `DeviceTy`.
- `MappingInfoTy::associatePtr` and `disassociatePtr` manage user-created host/device associations.
- `MappingInfoTy::lookupMapping` searches the ordered host-data-to-target map and records containment/extension flags.
- `MappingInfoTy::getTargetPointer` is the main enter-data mapping path for existing mappings, new allocations, USM/auto-zero-copy, present/close/hold modifiers, and H2D copies.
- `MappingInfoTy::getTgtPtrBegin` has variants for lookup during end/update paths.
- `eraseMapEntry` and `deallocTgtPtrAndEntry` remove mapping entries and free device allocations.
- `printCopyInfo` emits data-transfer diagnostics.

## Control Flow
Mapping lookup uses an ordered map keyed by host begin address. For nonzero sizes it checks whether the requested range is contained, extends before an existing range, or extends after one. `getTargetPointer` first looks up the entry, increments reference counts for contained mappings when requested, rejects explicit range extension, returns host pointers for unified shared memory or auto zero-copy when allowed, or allocates device memory and inserts a new `HostDataToTargetTy`.

After target pointer selection, `getTargetPointer` submits H2D copies for `to` mappings when the entry is new, `always` is present, or state tracking says the allocation is new in the current region. It avoids duplicate shadow-pointer clobbering, records/waits on events for atomic transfer ordering, and returns a `TargetPointerResultTy`. End-path lookup decrements/reset reference counts, marks last-use entries, and supports delayed deletion ownership via data-end thread counts.

## Dependencies
The file depends on `OpenMP/Mapping.h`, `PluginManager`, shared debug/requirements, `DeviceTy`, `HostDataToTargetTy`, `AsyncInfoTy`, `StateInfoTy`, and OpenMP requirement flags such as `OMP_REQ_UNIFIED_SHARED_MEMORY` and `OMPX_REQ_AUTO_ZERO_COPY`.

## Integration Points
The mapping layer is called by target-data and target-kernel flows in the broader libomptarget runtime. Public OpenMP APIs use it for `omp_target_is_present`, association/disassociation, and `omp_get_mapped_ptr`. `DeviceTy` provides allocation, deallocation, data movement, event, and plugin notification operations.

## Risks
Pointer-range arithmetic uses integer casts and must avoid overflow for large ranges. Explicit extension checks are central to correctness; a missed case could alias incompatible mappings. Reference-count and data-end-thread ownership are concurrency-sensitive. USM/auto-zero-copy intentionally returns host pointers, which changes copy and present semantics. Event use is conditional on configuration and backend support, so ordering behavior varies by target.

## Test/Build Signals
Tests should cover contained, zero-size, extends-before, extends-after, explicit-extension failure, implicit-extension handling, present/close/hold modifiers, USM and auto-zero-copy paths, duplicate mapper/shadow-pointer cases, event wait/record behavior, association/disassociation constraints, delayed deletion with concurrent data ends, and diagnostic table dumps.
