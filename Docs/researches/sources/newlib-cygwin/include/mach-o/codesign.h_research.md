# Research: sources/newlib-cygwin/include/mach-o/codesign.h

## Purpose

`mach-o/codesign.h` defines Mach-O code-signing magic constants, CodeDirectory external and internal structures, and hash type identifiers for BFD parsing of embedded signatures.

## Important APIs/Data Structures

Magic constants include `BFD_MACH_O_CS_MAGIC_EMBEDDED_SIGNATURE`, `BFD_MACH_O_CS_MAGIC_REQUIREMENT`, `BFD_MACH_O_CS_MAGIC_REQUIREMENTS`, `BFD_MACH_O_CS_MAGIC_CODEDIRECTORY`, `BFD_MACH_O_CS_MAGIC_EMBEDDED_ENTITLEMENTS`, and `BFD_MACH_O_CS_MAGIC_BLOB_WRAPPER`. `struct mach_o_codesign_codedirectory_external_v1` stores byte-array fields for the on-disk CodeDirectory v1 header. `struct mach_o_codesign_codedirectory_v1` stores parsed scalar fields such as `version`, `flags`, hash offsets/counts, code limit, hash size/type, page size, scatter offset, and team offset. Hash constants include `BFD_MACH_O_CS_NO_HASH`, `BFD_MACH_O_CS_HASH_SHA1`, `BFD_MACH_O_CS_HASH_SHA256`, and prestandard Skein values.

## Control Flow

There is no executable flow. A parser identifies a signature blob by magic, reads the external CodeDirectory byte fields, converts them to the internal scalar struct, and uses hash-type/page-count metadata to locate and interpret special and code-slot hashes.

## Dependencies

The internal structure uses BFD-style integer types such as `bfd_uint32_t` and `bfd_uint8_t`. Correct use depends on Mach-O load commands such as `LC_CODE_SIGNATURE` pointing to the signature data and on consumers performing endian conversion from the byte-array external form.

## Integration Points

This header plugs code-signature parsing into BFD's Mach-O support. It complements `mach-o/external.h` linkedit-data commands and `mach-o/loader.h` code-signature load command constants.

## Risks

The external struct is version-specific and only models the v1 CodeDirectory shape. Newer CodeDirectory versions may require fields not represented here. Hash type identifiers are numeric compatibility points, and malformed offsets or counts can point outside the signature blob if not validated.

## Test/Build Signals

Build signals include clean compilation with BFD integer typedefs. Runtime signals include recognizing embedded signature and CodeDirectory magic values, converting external byte fields to internal integers, accepting SHA-1/SHA-256 hash metadata, and rejecting signature blobs whose offsets, counts, or page-size fields exceed the available data.
