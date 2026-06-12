# Research: sources/newlib-cygwin/include/mach-o/external.h

## Purpose

`mach-o/external.h` declares the raw on-disk Mach-O structures used by BFD. Each field is stored as fixed-size `unsigned char` arrays so readers and writers can perform explicit endian conversion instead of relying on host struct layout.

## Important APIs/Data Structures

The header defines external structs for Mach-O headers, 32-bit and 64-bit sections, load commands, segment commands, relocation entries, symbol tables, `nlist` entries, thread commands, string/dylib/dysymtab commands, dylib module tables, table-of-contents entries, linkedit data, dyld info, version-min, encryption, FVMLIB, entry-point, source-version, data-in-code, fat headers, and fat arch records. Size constants such as `BFD_MACH_O_HEADER_SIZE`, `BFD_MACH_O_SECTION_SIZE`, `BFD_MACH_O_SECTION_64_SIZE`, `BFD_MACH_O_LC_SIZE`, `BFD_MACH_O_RELENT_SIZE`, `BFD_MACH_O_NLIST_SIZE`, and `BFD_MACH_O_NLIST_64_SIZE` define expected external sizes. Relocation helper macros decode scattered and non-scattered relocation fields, including endian-specific bit positions.

## Control Flow

This header has no functions. Mach-O readers first load a header, then walk `ncmds` load commands using `cmdsize`, decode command-specific external structs, and use offsets to reach sections, relocations, symbols, dyld info, code-signature linkedit data, and fat-archive members. Writers fill the same byte-array structures from internal BFD state.

## Dependencies

The file is standalone at the C level but depends conceptually on loader constants from `mach-o/loader.h`, relocation type constants from target headers, and BFD byte-order helpers. Consumers must not cast these byte arrays directly to host integers without conversion.

## Integration Points

It is the external-format partner to Mach-O internal BFD data structures. `mach_o_reloc_info_external` works with generic and target relocation constants; symbol structs work with `BFD_MACH_O_N_*` masks from `loader.h`; linkedit-data commands connect to code signing, data-in-code, and function-start metadata.

## Risks

Offset and size fields are untrusted file data and can overflow or overlap if not checked. Relocation bit positions differ by endianness for non-scattered entries, while scattered entries use a target-independent layout. The 32-bit and 64-bit structs have similar names but different field widths and size constants, making accidental cross-use a common parsing bug.

## Test/Build Signals

Build signals include successful compilation of Mach-O BFD code without host packing assumptions. Runtime signals include matching external size constants, correct endian conversion of headers and commands, valid load-command walking, correct scattered/non-scattered relocation extraction, and successful parsing of thin and fat Mach-O files.
