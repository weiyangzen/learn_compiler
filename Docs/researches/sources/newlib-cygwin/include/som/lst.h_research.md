# Research: sources/newlib-cygwin/include/som/lst.h

## Purpose
Defines external SOM library symbol table records and library entry metadata for BFD.

## Important APIs/Data Structures
`som_external_lst_header` captures version, magic, hashes, module counts, and locations. `som_external_lst_symbol_record` stores symbol flags, name, qualifier, module location, and symbol value. `som_external_som_entry` records a member location and size. Macros define library magic and symbol flags.

## Control Flow
Consumers parse the library header, locate hash and module tables, then walk symbol and member entries. No functions are declared.

## Dependencies
Standalone SOM format header, typically used alongside `som/aout.h` and BFD endian helpers.

## Integration Points
Used by SOM archive/library readers to index module members and exported symbols.

## Risks
The external records use byte arrays for multibyte data. Flag names include legacy spelling such as `LST_SYMBOL_INITIALY_FROZEN`, which callers may depend on.

## Test/Build Signals
SOM library tests should validate magic, version, symbol lookup, member offsets, and handling of hidden/secondary/common flags.
