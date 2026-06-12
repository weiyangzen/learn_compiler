# Research: sources/newlib-cygwin/include/vms/shl.h

## Purpose
Defines Alpha VMS Shareable Image List entries.

## Important APIs/Data Structures
`struct vms_shl` stores base address, pointer linkage between executable and shareable image SHL entries, GSMATCH ident, permanent context, size, flags, image control block address, and image name.

## Control Flow
Image activator fixup readers walk SHL entries referenced by EIAF, decode image names and base/context data, and use them for shareable image dependencies.

## Dependencies
Standalone external-format header.

## Integration Points
Used with `vms/eiaf.h` to model shareable image dependencies in VMS images.

## Risks
Image names are fixed-size ASCIC data and may not be NUL-terminated. Base/context values are external byte arrays and must be converted before use.

## Test/Build Signals
Tests should parse shareable image lists, validate size/flags, decode image names, and reject truncated entries.
