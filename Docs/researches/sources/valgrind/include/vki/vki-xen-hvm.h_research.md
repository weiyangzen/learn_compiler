# Research: sources/valgrind/include/vki/vki-xen-hvm.h

## Purpose
This header describes Xen HVM hypercall operation payloads for Valgrind. It covers HVM parameter get/set, interrupt routing, dirty VRAM tracking, memory type/access controls, trap injection, and alternate p2m operations.

## Important APIs/Data Structures
Important constants include `VKI_XEN_HVMOP_set_param`, `get_param`, PCI/ISA IRQ operations, `track_dirty_vram`, memory type/access operations, `inject_trap`, and `VKI_XEN_HVMOP_altp2m` subcommands. Important structures include `vki_xen_hvm_param`, PCI/ISA/link route structures, `vki_xen_hvm_track_dirty_vram`, `vki_xen_hvm_set_mem_type`, `vki_xen_hvm_set_mem_access`, `vki_xen_hvm_get_mem_access`, `vki_xen_hvm_inject_trap`, altp2m helper structures, and `vki_xen_hvm_altp2m_op`.

## Control Flow
No code runs here. HVM operation numbers select the expected payload. The altp2m interface adds a nested dispatch using `vki_xen_hvm_altp2m_op.cmd` and its union.

## Dependencies
It depends on Xen base types and guest-handle macros from `vki-xen.h`, including domain IDs and aligned 64-bit types.

## Integration Points
Xen HVM hypercall wrappers use these structures to classify guest memory as input, output, or in/out. Dirty bitmap output, memory-access query output, and altp2m view changes are the most wrapper-sensitive integration points.

## Risks
Many structures contain mixed-width integer fields where padding matters. `track_dirty_vram` and altp2m operations pass guest pointers that require correct output marking. Operation constants without wrapper coverage would leave possible gaps in Xen HVM analysis.

## Test/Build Signals
Xen-enabled compilation validates structure references. Runtime signals include HVM guest management operations under Valgrind, especially parameter queries, dirty VRAM tracking, memory access queries, trap injection, and altp2m workflows.
