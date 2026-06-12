# Research: sources/valgrind/include/vki/vki-xen-sysctl.h

## Purpose
This header defines Valgrind's model of the Xen `sysctl` ABI. `sysctl` is a privileged hypervisor-wide control/query interface for console reading, physical host information, domain listing, CPU pool operations, debug keys, topology, and NUMA data.

## Important APIs/Data Structures
The file defines `VKI_XEN_SYSCTL_*` command numbers and versioned structures for supported interface versions. Important payloads include `vki_xen_sysctl_readconsole`, versioned `getdomaininfolist` structures, `vki_xen_sysctl_cpupool_op`, `vki_xen_sysctl_debug_keys`, `vki_xen_sysctl_topologyinfo`, `vki_xen_sysctl_numainfo`, versioned `physinfo` structures, `vki_xen_sysctl_sched_id`, and the top-level `vki_xen_sysctl` union.

## Control Flow
No runtime code is implemented. Dispatch is encoded by `vki_xen_sysctl.cmd` and `interface_version`; wrappers use those fields to select the relevant union member and versioned layout.

## Dependencies
It depends on `vki-xen.h` and `vki-xen-domctl.h` types, especially versioned `vki_xen_domctl_getdomaininfo_*` payloads used by `getdomaininfolist` buffers.

## Integration Points
Xen sysctl wrappers use this header to mark console buffers, domain-list buffers, CPU maps, topology arrays, NUMA arrays, and debug-key strings. It is tightly coupled to domctl version definitions because sysctl domain listing returns domctl-style records.

## Risks
Versioning is the main risk. A `getdomaininfolist` buffer type must match the requested sysctl interface version, and `physinfo` field ordering changes between variants. Guest handles often point to arrays with lengths stored in nearby fields.

## Test/Build Signals
Xen builds validate structure dependencies. Runtime validation should cover console reads, physical info queries, topology and NUMA queries, CPU pool operations, and domain list enumeration across supported interface versions.
