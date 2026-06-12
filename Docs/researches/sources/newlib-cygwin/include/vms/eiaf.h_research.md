# Research: sources/newlib-cygwin/include/vms/eiaf.h

## Purpose
Defines the Alpha VMS Extended Image Activator Fixup section header.

## Important APIs/Data Structures
`struct vms_eiaf` stores version, image-activator and shareable-image links, fixed size, flags, offsets to relocation/address/code/linkage/change-protection/shareable-image-list data, shareable image counts, context, image base, and linkage-pair-with-signature fixups.

## Control Flow
Image readers locate the EIAF from the image header, then use its offset fields to parse fixup subsections and shareable image metadata.

## Dependencies
Standalone external image-format header.

## Integration Points
Works with `eihd.h`, `eicp.h`, and `shl.h` in image activation and relocation handling.

## Risks
Every offset must be validated against the image section bounds. Field names include a comment typo for quadword, but layout is the real contract.

## Test/Build Signals
Image fixtures should validate fixup offset decoding, shareable image list counts, base address handling, and truncated-section rejection.
