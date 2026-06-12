# Research: sources/valgrind/include/vki/vki-xen-physdev.h

## Purpose
This header models the Xen physical-device operations needed by Valgrind, specifically physical IRQ mapping and unmapping for passthrough and MSI/GSI scenarios.

## Important APIs/Data Structures
It defines PIRQ mapping type constants such as `VKI_XEN_MAP_PIRQ_TYPE_MSI`, `GSI`, `MSI_SEG`, and `MULTI_MSI`. It declares operation constants `VKI_XEN_PHYSDEVOP_map_pirq` and `VKI_XEN_PHYSDEVOP_unmap_pirq`, plus `vki_xen_physdev_map_pirq` and `vki_xen_physdev_unmap_pirq`.

## Control Flow
There is no runtime control flow. The physical-device operation number determines whether the map or unmap structure is expected.

## Dependencies
The file depends on Xen base domain and integer types from `vki-xen.h`.

## Integration Points
The Xen physdev wrapper uses these structures to understand which fields are input and which can be output, especially `pirq` and `entry_nr` for multi-MSI mapping.

## Risks
The map structure has field semantics that change by mapping type. `bus` encodes segment information in high bits for some types, and `pirq` can be both input and output. Misclassification can lead to incorrect memory-definedness tracking around device passthrough setup.

## Test/Build Signals
Xen builds validate compile-time availability. Runtime confidence requires passthrough/MSI setup operations under Valgrind or dedicated physdev hypercall tests.
