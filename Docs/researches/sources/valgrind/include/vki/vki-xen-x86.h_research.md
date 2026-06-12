# Research: sources/valgrind/include/vki/vki-xen-x86.h

## Purpose
This header supplies x86-specific Xen ABI types for Valgrind. It defines guest-handle representation differences for i386 versus x86_64, CPU register layouts, vCPU context layout, and HVM save-record structures for CPU and MTRR state.

## Important APIs/Data Structures
Key macros include `___DEFINE_VKI_XEN_GUEST_HANDLE`, `VKI_XEN_GUEST_HANDLE`, `VKI_XEN_GUEST_HANDLE_64`, `vki_xen_uint64_aligned_t`, `VKI_DECLARE_HVM_SAVE_TYPE`, `VKI_HVM_SAVE_TYPE`, `VKI_HVM_SAVE_LENGTH`, and `VKI_HVM_SAVE_CODE`. Important structures are architecture-specific `vki_xen_cpu_user_regs`, `vki_xen_trap_info`, `vki_xen_vcpu_guest_context`, `vki_hvm_hw_cpu`, and `vki_hvm_hw_mtrr`.

## Control Flow
The only control flow is preprocessor selection between 32-bit and 64-bit layouts. On i386, guest handles include a 64-bit aligned representation for compatibility; on x86_64, normal guest handles are used for 64-bit handles.

## Dependencies
It depends on common `vki_uint*` integer types and is included by `vki-xen.h` after Xen base handle macros are introduced. It assumes `__i386__` or `__x86_64__`.

## Integration Points
This file underpins nearly every Xen header because guest handles and aligned 64-bit fields are used throughout domctl, sysctl, memory, HVM, and event-channel structures. VCPU context and HVM save types integrate with domctl context operations.

## Risks
Alignment and pointer-size handling are the central risks. A wrong guest-handle representation on 32-bit builds can corrupt wrapper interpretation of 64-bit guest pointers. CPU register ordering and HVM save type codes must match Xen exactly.

## Test/Build Signals
Both 32-bit and 64-bit Xen-capable builds are needed for coverage. Runtime signals include vCPU context get/set and HVM context partial queries, especially `CPU` and `MTRR` save records.
