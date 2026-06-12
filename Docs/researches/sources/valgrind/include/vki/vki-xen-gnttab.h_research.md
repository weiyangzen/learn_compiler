# Research: sources/valgrind/include/vki/vki-xen-gnttab.h

## Purpose
This header defines grant-table operation constants and the setup-table request shape for Xen support in Valgrind. Grant tables are Xen's cross-domain page-sharing mechanism.

## Important APIs/Data Structures
It defines `vki_xen_grant_ref_t`, `VKI_XEN_GNTTABOP_*` operation numbers for map, unmap, setup, transfer, copy, query, version, and swap operations, and `struct vki_xen_gnttab_setup_table`. The setup structure has input domain/frame-count fields, an output status, and a guest-handle frame list.

## Control Flow
There is no executable flow. Hypercall dispatch is external and keyed by the operation number; this header supplies the ABI shape for wrapper interpretation.

## Dependencies
The header depends on `vki-xen.h` for `vki_xen_domid_t`, guest-handle definitions, and integer types. The `frame_list` guest handle uses Xen's guest pointer abstraction.

## Integration Points
Valgrind Xen syscall wrappers use this to mark grant table setup buffers as read or written. Toolstack operations that initialize grant tables can therefore be analyzed without spurious memory errors.

## Risks
The modeled data structure covers only setup-table details. Other grant operations have constants but no local request structures, so support is partial. Incorrectly treating `frame_list` as input instead of output would skew Memcheck results.

## Test/Build Signals
Builds with Xen support verify type availability. Runtime confidence comes from Xen workloads that perform grant-table setup or query paths under Valgrind.
