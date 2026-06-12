# Research: sources/valgrind/include/vki/vki-xen-evtchn.h

## Purpose
This header models a small subset of Xen event-channel operations for Valgrind. Event channels are Xen's notification mechanism between domains, vCPUs, physical IRQs, and the hypervisor.

## Important APIs/Data Structures
The file defines event-channel command numbers from `VKI_XEN_EVTCHNOP_bind_interdomain` through `VKI_XEN_EVTCHNOP_reset`, the `vki_xen_evtchn_port_t` port type, and a guest handle for ports. The implemented request structure is `vki_xen_evtchn_alloc_unbound`, embedded in `vki_xen_evtchn_op` under `u.alloc_unbound`.

## Control Flow
No runtime control flow exists. A Xen event-channel hypercall passes a `vki_xen_evtchn_op` with a `cmd` value, and the relevant union member describes the argument payload.

## Dependencies
It depends on Xen base declarations from `vki-xen.h`, especially `vki_xen_domid_t`, guest-handle macros, and integer typedefs.

## Integration Points
Valgrind's Xen wrapper layer uses this header to understand event-channel hypercall argument layout and to identify output fields such as the allocated port in `alloc_unbound`.

## Risks
Only `alloc_unbound` is actively modeled in the union; other event-channel suboperations are named but commented out. Wrapper code must not assume structure definitions exist for every command number. Incorrect output marking of `port` would lead to false uninitialised-memory reports.

## Test/Build Signals
Xen-enabled builds catch declaration issues. Runtime validation needs a Xen guest/toolstack workload that calls event-channel operations, particularly `alloc_unbound`. There is no direct unit test in this header.
