# Research: sources/newlib-cygwin/include/vms/eisd.h

## Purpose
Defines Alpha VMS Extended Image Section Descriptor records and related section flags, match controls, section types, lengths, and field offsets.

## Important APIs/Data Structures
`struct vms_eisd` stores version, descriptor size, section size, virtual address, flags, VBN, page-fault cluster, match control, type, optional global ident, and global section name. Macros define section flags such as global, copy-on-reference, demand-zero, writable, fixup, vector, executable, quad length, and 64-bit allocation.

## Control Flow
Image readers walk the EISD list from `EIHD.isdoff`, using each `eisdsize` to advance and flags/type to create image sections and global-section bindings.

## Dependencies
Standalone but integrated with `eihd.h` and internal VMS section maps.

## Integration Points
Used to map VMS image sections to BFD sections and to drive memory protection, VBN file mapping, and global section handling.

## Risks
`EISD__K_LENEND` allows end-marker/next-block records shorter than full descriptors, so parsers must branch on size. Global names include fixed storage with possible quad-length prefix.

## Test/Build Signals
Tests should cover normal, global, stack, executable, demand-zero, fixup, and 64-bit allocation descriptors plus malformed `eisdsize`.
