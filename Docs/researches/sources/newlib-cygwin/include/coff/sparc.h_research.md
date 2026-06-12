# Research: sources/newlib-cygwin/include/coff/sparc.h

## Purpose
`coff/sparc.h` defines SPARC COFF target details with custom symbol, aux, and relocation layouts. It imports generic file/section/line records but overrides symbol and aux records to 20-byte forms.

## Important APIs/Data Structures
Important constants include `SPARCMAGIC`, `LYNXCOFFMAGIC`, `OMAGIC`, `ZMAGIC`, `STMAGIC`, `SHMAGIC`, `_TV`, `_INIT`, `_FINI`, `E_SYMNMLEN`, `E_FILNMLEN`, `E_DIMNUM`, `SYMESZ`, `AUXESZ`, and `RELSZ`. Key structures include `external_syment`, `external_auxent`, and `external_reloc` with spare and offset fields.

## Control Flow
The header disables generic symbol and aux definitions before including `coff/external.h`, then supplies SPARC-specific symbol/aux layouts. Readers validate SPARC or Lynx magic, parse 20-byte symbols and aux entries, and consume 16-byte relocations.

## Dependencies
It includes `coff/external.h` for generic file, optional, section, and line records. It depends on generic COFF storage and type constants from internal consumers.

## Integration Points
SPARC COFF BFD support uses this header for object recognition, symbol-table parsing, special `.tv`, `.init`, and `.fini` sections, and relocation decoding. Lynx COFF support is recognized through the shared magic value.

## Risks
The 20-byte symbol and aux sizes differ from generic COFF's 18-byte layout. The relocation includes both `r_spare` and `r_offset`; generic relocation readers cannot be reused blindly. The disabled dbx union branch hints at legacy/debug ambiguity.

## Test/Build Signals
Tests should parse SPARC and Lynx COFF samples, verify 20-byte symbol and aux records, inspect `.tv`/`.init`/`.fini` sections, and round-trip 16-byte relocation records.
