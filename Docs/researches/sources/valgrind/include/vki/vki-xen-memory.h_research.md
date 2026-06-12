# Research: sources/valgrind/include/vki/vki-xen-memory.h

## Purpose
This header models Xen memory hypercall operations and their argument structures for Valgrind. It covers reservation changes, memory maps, machine-to-physical frame lists, physmap insertion/removal, and memory event operations.

## Important APIs/Data Structures
The file defines `VKI_XENMEM_*` operation constants such as `increase_reservation`, `decrease_reservation`, `populate_physmap`, `memory_map`, `machine_memory_map`, `add_to_physmap`, `remove_from_physmap`, sharing counters, access operations, and `claim_pages`. Structures include `vki_xen_memory_map`, `vki_xen_foreign_memory_map`, `xen_memory_reservation`, `vki_xen_machphys_mfn_list`, `vki_xen_add_to_physmap`, `vki_xen_remove_from_physmap`, and `vki_xen_mem_event_op`.

## Control Flow
There is no local control flow. Xen memory hypercalls dispatch by operation number, and each structure encodes the memory ranges or frame arrays that the wrapper must inspect.

## Dependencies
The header depends on base Xen types from `vki-xen.h`, especially guest handles, `vki_xen_pfn_t`, `vki_xen_ulong_t`, and `vki_xen_domid_t`.

## Integration Points
Valgrind's Xen wrappers use these declarations to model memory passed to `__VKI_XEN_memory_op`. Reservation and frame-list operations are important for marking arrays of PFNs as input or output.

## Risks
Guest-handle fields often point to arrays whose length is stored in nearby fields. Wrong length interpretation can produce missed memory checks or false positives. The `xen_memory_reservation` structure lacks the `vki_` prefix, so naming must match wrapper expectations exactly.

## Test/Build Signals
Builds with Xen support catch type mismatch. Runtime validation needs Xen memory management operations under Valgrind, such as populate/decrease reservation, physmap mapping, and memory map queries.
