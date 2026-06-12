# Research: sources/valgrind/include/vki/vki-xen-version.h

## Purpose
This header defines Xen version-query operation constants and result structures for Valgrind. It lets wrappers understand requests to query hypervisor version strings, compiler metadata, capabilities, changeset, platform parameters, feature maps, page size, guest handle size, and command line.

## Important APIs/Data Structures
The file defines `VKI_XENVER_*` selectors from `version` through `commandline`. Data shapes include `vki_xen_extraversion_t`, `vki_xen_compile_info`, `vki_xen_capabilities_info_t`, `vki_xen_changeset_info_t`, `vki_xen_platform_parameters`, `vki_xen_feature_info`, and `vki_xen_commandline_t`.

## Control Flow
There is no runtime flow. The `__VKI_XEN_xen_version` hypercall selector determines which result type is returned through the supplied pointer.

## Dependencies
It depends on common integer types from `vki-xen.h` and the Xen wrapper context that maps selectors to output sizes.

## Integration Points
Valgrind Xen wrappers use these declarations to mark version-query output buffers as defined. Toolstack version probes under Valgrind rely on the correct fixed string sizes.

## Risks
Fixed-size string buffers create risk if sizes differ from the Xen ABI. `vki_xen_feature_info` is an in/out structure, so wrappers must read `submap_idx` and write `submap`.

## Test/Build Signals
Xen builds validate declarations. Runtime validation comes from hypervisor version and capability queries run under Valgrind.
