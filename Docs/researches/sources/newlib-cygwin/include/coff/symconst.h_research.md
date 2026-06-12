# Research: sources/newlib-cygwin/include/coff/symconst.h

## Purpose
`coff/symconst.h` defines the constant vocabulary for MIPS/Third Eye ECOFF symbolic debug records. It assigns numeric codes for debug levels, magic values, languages, storage classes, symbol types, type qualifiers, and base types.

## Important APIs/Data Structures
The header is macro-only. Important groups include `GLEVEL_*`, `magicSym`, `magicSym2`, `lang*`, `sc*` storage classes, `st*` symbol types, `tq*` type qualifiers, and `bt*` base types. Notable collision comments identify `langStdc` and `langCplusplus` sharing value 9.

## Control Flow
There is no runtime control flow. Producers encode these constants into `SYMR`, `FDR`, `TIR`, and related debug records; consumers decode numeric fields back into source-language, symbol-kind, storage, and type information.

## Dependencies
The header has no includes and is consumed by the ECOFF symbol model in `coff/sym.h` and by external ECOFF debug swapping code.

## Integration Points
Assemblers and compilers use these constants when emitting ECOFF debug information. BFD, symbol dumpers, and debuggers use them when interpreting or presenting ECOFF debug data.

## Risks
Several values intentionally overlap for compatibility, including language and storage-class aliases. `langMax`, `scMax`, `stMax`, and `tqMax` document field capacity assumptions; adding values outside those ranges would require bit-layout changes elsewhere. Misspelled or legacy names are part of the ABI and should not be cleaned up casually.

## Test/Build Signals
Useful checks include decoding known ECOFF objects for C, C++, assembly, and Fortran language codes, verifying storage class display, and ensuring type qualifier/base type combinations are stable across debug read/write round trips.
