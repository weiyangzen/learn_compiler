# Research: sources/newlib-cygwin/newlib/libc/include/elf.h

## Purpose
This header defines ELF object-file types, structures, constants, dynamic tags, symbol encodings, program/section header definitions, and relocation constants. It is derived from musl's `elf.h`.

## Important APIs/data structures
It defines fixed-width ELF typedefs for 32-bit and 64-bit classes, including `Elf32_Ehdr`, `Elf64_Ehdr`, addresses, offsets, words, sections, and version symbols. It provides constants for identification bytes, object types, machine IDs, section types/flags, symbol binding/type/visibility, program headers, dynamic entries, note types, and many architecture-specific relocations.

## Control flow
There is no runtime flow. Consumers interpret binary ELF data using the declared layout structs and numeric constants.

## Dependencies
It includes `stdint.h` and wraps declarations for C++ linkage. The ABI layouts depend on exact fixed-width integer definitions.

## Integration points
Linkers, loaders, object parsers, debuggers, and toolchain utilities include this file to parse and emit ELF files. It is independent from the iconv code but part of the same public libc include surface.

## Risks
ELF constants are ABI contracts; changing values breaks binary tooling. Struct layout must match the ELF specification exactly, including field widths. Architecture-specific relocation lists can lag toolchain additions.

## Test/build signals
Tests should verify struct sizes/offsets, parse known ELF32/ELF64 files, and compile target-specific relocation users. Toolchain integration tests are the strongest signal for this header.
