# Research: sources/valgrind/include/vki/vki-xen-domctl.h

## Purpose
This header defines Valgrind's modeled Xen `domctl` ABI. `domctl` is a privileged Xen hypercall interface for domain lifecycle, vCPU state, memory permissions, HVM context, device assignment, event monitoring, and related domain management operations.

## Important APIs/Data Structures
The file declares many `VKI_XEN_DOMCTL_*` command numbers and versioned structure variants for Xen 4.1 through later interfaces. Central structures include `vki_xen_domctl`, `vki_xen_domctl_createdomain`, versioned `getdomaininfo` structures, `vki_xen_domctl_vcpuaffinity_*`, `vki_xen_domctl_shadow_op`, `vki_xen_domctl_vcpucontext`, scheduler data, IRQ/IOMEM/IOPORT permission structures, TSC info variants, HVM context structures, device assignment variants, vm/mem event operations, vCPU MSR arrays, and monitor operation variants.

## Control Flow
There is no runtime control flow. The effective dispatch is encoded as `struct vki_xen_domctl { cmd, interface_version, domain, union u; }`; syscall wrappers choose a union member based on `cmd` and `interface_version`.

## Dependencies
It depends on `vki-xen.h` for Xen base types, guest-handle macros, `vki_xen_domid_t`, `vki_xen_uint64_aligned_t`, `vki_xenctl_bitmap`, and `vki_xen_vcpu_guest_context_t`. It is also coordinated with Xen syscall wrapping logic, explicitly noted by comments referencing `syswrap-xen.c`.

## Integration Points
The primary integration point is Valgrind's Xen hypercall/syscall wrapper layer, which uses these definitions to mark input, output, and in/out memory for Memcheck and related tools. Tooling that inspects guest domain state or HVM save records relies on these layouts.

## Risks
The risk is high because `domctl` is heavily versioned. A union member mapped to the wrong interface version can cause Valgrind to read or write the wrong guest memory ranges. Several operations are intentionally commented out, so wrapper support may be partial. The union includes fixed padding, making structure size and alignment especially important.

## Test/Build Signals
Builds with Xen support validate syntax and type dependencies. Runtime signals require Xen domctl wrapper tests or real Xen toolstack operations under Valgrind, especially domain info listing, vCPU context access, HVM context access, and monitor/mem-event operations across supported interface versions.
