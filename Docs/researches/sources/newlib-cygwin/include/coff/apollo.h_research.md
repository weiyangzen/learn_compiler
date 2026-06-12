# Research: sources/newlib-cygwin/include/coff/apollo.h

## Purpose
`coff/apollo.h` adapts generic COFF definitions for Apollo M68K systems. It adds Apollo magic numbers, an Apollo optional header, special section names, relocation layout variants, and Apollo-specific section flags.

## Important APIs/Data Structures
The file defines `APOLLOM68KMAGIC`, M68K magic aliases, `M68KBADMAG`, an Apollo `AOUTHDR`, section-name helpers `s_zeroes` and `s_offset`, special section names such as `_SRI`, `_MIR`, `_APTV`, `_INLIB`, `_RWDI`, and `_UNWIND`, plus `external_reloc` and `STYP_*` Apollo section flags.

## Control Flow
The header sets `DO_NOT_DEFINE_AOUTHDR` and `L_LNNO_SIZE` before including `coff/external.h`, then supplies the target optional header and relocation format. Readers validate Apollo/M68K magic, interpret Apollo section flags, and choose relocation size depending on whether a long relocation layout is enabled by surrounding configuration.

## Dependencies
It depends on `coff/external.h` for base COFF records and on M68K COFF conventions for several magic values and a.out constants.

## Integration Points
Apollo COFF support plugs into BFD's M68K-family object handling while preserving Apollo-specific shared-library/resource/unwind sections. Assemblers and linkers use the relocation and section flag definitions when producing Apollo objects.

## Risks
The file overlaps heavily with generic M68K definitions but changes optional headers and section semantics. Conditional relocation size can create object compatibility issues. Many Apollo-only section flags occupy high bits and must not be masked away by generic COFF code.

## Test/Build Signals
Useful tests include recognizing Apollo and ordinary M68K magic values, reading optional header size `AOUTSZ`, dumping Apollo special sections, and round-tripping relocation records with both 10-byte and 14-byte layouts where configured.
