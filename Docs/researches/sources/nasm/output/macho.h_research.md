# Research: sources/nasm/output/macho.h

## Purpose
Defines Mach-O constants and structure layouts used by NASM Mach-O output backends.

## Important APIs/Data Structures
Provides magic numbers, CPU/file/load-command constants, section/symbol/relocation flags, platform X-macro `MACHO_ALL_PLATFORMS`, and structs for headers, segment commands, sections, symbol tables, relocation entries, nlists, and build version commands.

## Control Flow
Header-only; consumers use these constants and structs while emitting Mach-O files.

## Dependencies
Depends on `compiler.h` and fixed-width integer types. Bitfield layout in `macho_relocation_info_t` depends on compiler conventions matching intended serialization or being handled carefully by consumers.

## Integration Points
Used by Mach-O 32-bit and 64-bit object output code to serialize object headers, sections, relocations, symbols, and platform metadata.

## Risks
Mach-O is sensitive to exact structure sizes, endian/layout assumptions, and platform IDs. New Apple platforms require updates to `MACHO_ALL_PLATFORMS`.

## Test/Build Signals
Generate Mach-O objects and validate with `otool`, `llvm-objdump`, or linker tests on Apple-compatible toolchains.
