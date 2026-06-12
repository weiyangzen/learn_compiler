# Research: sources/valgrind/include/vki/vki-xen-mmuext.h

## Purpose
This header defines Xen MMU extension operation numbers and the `vki_xen_mmuext_op` request structure. It lets Valgrind model hypercalls that pin/unpin page tables, change base pointers, flush TLBs, invalidate pages, set LDTs, clear/copy pages, and mark superpages.

## Important APIs/Data Structures
The operation constants are `VKI_XEN_MMUEXT_*` values from `PIN_L1_TABLE` through `UNMARK_SUPER`. `struct vki_xen_mmuext_op` contains a command and two unions: `arg1` carries an MFN or linear address, while `arg2` carries an entry count, vCPU mask guest handle, or source MFN.

## Control Flow
No executable logic is present. Callers provide an array of operations to the Xen MMU extension hypercall, and the command determines which union fields are meaningful.

## Dependencies
It depends on `vki-xen.h` for guest handles and page-frame types. `VKI_XEN_GUEST_HANDLE(const_void)` is used for multi-vCPU mask operations.

## Integration Points
Valgrind Xen wrappers use this layout for `__VKI_XEN_mmuext_op`, especially to mark arrays of `vki_xen_mmuext_op` and any referenced vCPU masks.

## Risks
The same union fields carry different meanings for different commands. Wrapper code must branch on `cmd` before deciding whether an argument is an address, PFN, count, or guest pointer. Incorrect handling could miss guest memory reads for vCPU masks.

## Test/Build Signals
Xen-enabled builds validate declarations. Runtime signals come from paravirtualized Xen guests or toolstack operations that perform MMU extension hypercalls, particularly TLB flush multi and page-table pinning.
