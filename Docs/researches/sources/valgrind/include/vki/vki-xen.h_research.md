# Research: sources/valgrind/include/vki/vki-xen.h

## Purpose
This is the umbrella Xen kernel-interface header for Valgrind. It enables Xen support, defines top-level Xen hypercall numbers, creates base Xen domain and guest-handle types, selects the architecture-specific Xen header, and includes the individual Xen operation-family headers.

## Important APIs/Data Structures
The file defines `ENABLE_XEN`, top-level `__VKI_XEN_*` hypercall constants such as `memory_op`, `multicall`, `grant_table_op`, `mmuext_op`, `sched_op`, `event_channel_op`, `hvm_op`, `sysctl`, `domctl`, and `tmem_op`. It defines guest-handle helper macros, `vki_xen_domain_handle_t`, `vki_xen_domid_t`, guest handles for primitive types, and `struct vki_xenctl_bitmap`.

## Control Flow
There is no runtime control flow. Preprocessor control selects `vki-xen-x86.h` for i386/x86_64 and errors for unsupported architectures. The include order establishes base types first, then operation-family payloads.

## Dependencies
It depends on architecture macros and common Valgrind integer typedefs. All included Xen headers depend back on the base types and guest-handle macros declared here.

## Integration Points
This header is the single include point for Valgrind code that handles Xen hypercalls. It integrates domctl, sysctl, MMU extension, scheduler, memory, event-channel, grant-table, version, HVM, tmem, XSM, and physdev definitions.

## Risks
Because this file controls include order and guest-handle definitions, a change can break every Xen wrapper. Unsupported architecture behavior is explicit, so adding non-x86 Xen support requires new per-architecture types. Hypercall number drift would affect all Xen decoding.

## Test/Build Signals
Any Xen-enabled Valgrind build exercises this header. Runtime signals come from Xen hypercall wrapper tests or toolstack workloads covering multiple operation families.
