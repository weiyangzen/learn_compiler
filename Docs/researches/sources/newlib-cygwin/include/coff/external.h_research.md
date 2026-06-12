# Research: sources/newlib-cygwin/include/coff/external.h

## Purpose
`coff/external.h` defines the generic external COFF wire-format records used by many target-specific COFF headers. It serializes all fields as character arrays to keep file layout independent of host C structure packing and integer size.

## Important APIs/Data Structures
Key declarations are `struct external_filehdr`, `external_aouthdr`, `external_aouthdr64`, `struct external_scnhdr`, `struct external_lineno`, `struct external_syment`, and `union external_auxent`. Important macros include `FILHDR`, `FILHSZ`, `AOUTHDRSZ`, `AOUTSZ`, `SCNHDR`, `SCNHSZ`, `LINENO`, `LINESZ`, `SYMENT`, `SYMESZ`, `AUXENT`, `AUXESZ`, `E_SYMNMLEN`, `E_FILNMLEN`, and type-field masks such as `N_BTMASK`.

## Control Flow
Target headers set configuration macros such as `L_LNNO_SIZE`, `DO_NOT_DEFINE_AOUTHDR`, `DO_NOT_DEFINE_SYMENT`, or `INCLUDE_COMDAT_FIELDS_IN_AUXENT` before inclusion. The resulting declarations define the external record layout that BFD swap code reads and writes.

## Dependencies
The header expects BFD host/target conversion helpers such as `H_GET_16`, `H_GET_32`, `H_PUT_16`, and `H_PUT_32` for line-number macros. It is included by many architecture headers in this work set.

## Integration Points
Architecture-specific COFF headers reuse this base layout and then add magic numbers, flags, and relocation records. BFD COFF backends use the sizes and record aliases to parse file headers, optional headers, sections, line numbers, symbols, and aux entries.

## Risks
Pre-include macros alter the shape of declarations, so include order matters. `L_LNNO_SIZE` changes line-number record size and accessor width. Optional COMDAT fields change aux entry layout. Consumers must use conversion macros instead of casting byte arrays to integers.

## Test/Build Signals
Good signals include compiling each COFF target header that includes this file, checking `FILHSZ`, `SCNHSZ`, `SYMESZ`, and `AUXESZ` against expected target sizes, and parsing known COFF objects with 2-byte and 4-byte line-number variants.
