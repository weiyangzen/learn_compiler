# Research: sources/newlib-cygwin/include/vms/eihd.h

## Purpose
Defines the Alpha VMS Extended Image Header, the top-level descriptor for image layout, activation, symbols/debug data, fixups, privileges, flags, and image identity offsets.

## Important APIs/Data Structures
`struct vms_eihd` contains version, size, offsets to ISD/activation/symbol-debug/image-ident/patch data, virtual addresses for fixups and symbol vector, image type/subtype, IO requests, privilege mask, header blocks, linker flags, match control, symbol vector size, memory block size, and fixup/noopt offsets. Macros define major/minor IDs, image types, subtypes, linker flags, and field offsets.

## Control Flow
Image readers decode EIHD first, validate version and size, then follow offsets to section descriptors, activation data, symbol/debug tables, image identification, and fixup records.

## Dependencies
Standalone external-format header that coordinates with many other `vms/eih*.h`, `eisd.h`, and `eiaf.h` headers.

## Integration Points
Central integration point for VMS image support in BFD. It drives where all subordinate image records are found.

## Risks
The fixed struct includes a large filler area while `EIHD__C_LENGTH` documents a smaller core length, so consumers must respect recorded size/offsets instead of blindly using `sizeof`. Offsets and flags are file ABI.

## Test/Build Signals
Tests should validate version constants, offset macros, executable versus linkable images, linker flag decoding, and malformed header size/offset combinations.
