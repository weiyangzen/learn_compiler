# Research: sources/yasm/tools/xdf/xdf.h

## Purpose
`xdf.h` defines the on-disk Extended Dynamic Object Format structures, constants, flags, and fixed record sizes used by the XDF dumper.

## Important APIs/Data Structures
- Fixed-width aliases `u8`, `u16`, `u32`, and `u64` from `<stdint.h>`.
- `XDF_MAGIC` identifies valid files.
- Section flags include absolute, flat, BSS, and use16/use32/use64.
- Symbol flags include extern, global, and EQU.
- Relocation type/size enums describe REL/WRT/RIP/SEG and 8/16/32/64-bit relocations.
- `FILE_HEADER`, `SECTION_HEADER`, `SYMBOL_ENTRY`, and `RELOCATION_ENTRY` mirror serialized records with explicit size macros.

## Control Flow
This header has no runtime control flow. Consumers read/write fields in the exact order specified by the format comments and size macros.

## Dependencies
It depends only on `<stdint.h>` and compiler support for the fixed-width types.

## Integration Points
`xdfdump.c` includes this header to parse and print XDF object files. Other Yasm object-format code outside this listed subset likely writes the same structures.

## Risks
The C struct layout may include padding, so code should use the explicit size macros and field-by-field I/O as `xdfdump.c` mostly does. Endianness is not abstracted in this header.

## Test/Build Signals
Valid XDF files should have `f_magic == XDF_MAGIC` and offsets consistent with the size macros. Cross-platform tests should check 32-bit/64-bit hosts and endian assumptions.
