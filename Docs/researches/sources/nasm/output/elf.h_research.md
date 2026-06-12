# Research: sources/nasm/output/elf.h

## Purpose
Defines ELF constants, relocation types, and 32/64-bit structure layouts used by NASM ELF output modules.

## Important APIs/Data Structures
Includes program/section/file constants, `Elf32_*` and `Elf64_*` typedefs, dynamic entries, relocation records, symbol records, ELF headers, program headers, section headers, note headers, and relocation type enums for i386 and x86-64.

## Control Flow
Header-only; it supplies compile-time constants and binary layout structs to output code.

## Dependencies
Depends on `compiler.h` and fixed-width integer types. Consumers must handle endian serialization explicitly.

## Integration Points
Used by ELF backends and DWARF/debug emitters to write standards-compatible object files and relocations.

## Risks
Struct packing and field widths must match ELF ABI expectations. Relocation enum omissions or wrong values directly affect linker compatibility.

## Test/Build Signals
Assemble ELF32/ELF64 fixtures and validate headers, symbols, sections, and relocations with `readelf`, `objdump`, and linker smoke tests.
