# Research: sources/valgrind/include/vki/vki-xen-xsm.h

## Purpose
This header models the Xen XSM/FLASK security operation interface for Valgrind. It focuses on command numbering and the SID-to-context/context-to-SID payload shape.

## Important APIs/Data Structures
The file defines `VKI_XEN_FLASK_INTERFACE_VERSION`, `vki_xen_flask_sid_context`, and `vki_xen_flask_op`. FLASK command constants include load, get/set enforce, context/SID conversion, access, create, relabel, boolean operations, AVC stats, ocontext operations, peer SID, and relabel-domain.

## Control Flow
There is no executable flow. The top-level `vki_xen_flask_op.cmd` selects the operation, while `interface_version` gates ABI compatibility. Only `sid_context` is actively present in the union.

## Dependencies
It depends on `vki-xen.h` for guest handles and integer types.

## Integration Points
The Xen XSM wrapper uses these declarations to mark context string buffers and SID fields for FLASK security operations. The `sid_context` payload is used for both context-to-SID and SID-to-context conversions.

## Risks
Most FLASK payload structures are commented out, so command constants outnumber modeled structures. The `context` guest handle and `size` field can be input or output depending on command, requiring command-aware wrapper logic.

## Test/Build Signals
Xen-enabled builds validate the type surface. Runtime validation requires XSM/FLASK enabled Xen operations, especially context/SID conversion calls under Valgrind.
