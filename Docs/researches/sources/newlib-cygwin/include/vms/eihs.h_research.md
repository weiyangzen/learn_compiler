# Research: sources/newlib-cygwin/include/vms/eihs.h

## Purpose
Defines the Alpha VMS Extended Image Symbols and Debug table descriptor.

## Important APIs/Data Structures
`struct vms_eihs` stores version, DST virtual block number and size, GST virtual block number and size, DMT virtual block number and size. Macros provide field offsets.

## Control Flow
Image readers use this descriptor to locate debug symbol table, global symbol table, and debug module table blocks in the image.

## Dependencies
Standalone header, semantically tied to `vms/dst.h` and `vms/dmt.h`.

## Integration Points
Connects the top-level image header to debug and global-symbol data for BFD readers.

## Risks
VBN fields are block-based, not byte offsets, and must be converted with the correct block size. Size validation is required before reading tables.

## Test/Build Signals
Fixture tests should verify VBN-to-offset conversion, zero-size absent tables, and offset macro consistency.
