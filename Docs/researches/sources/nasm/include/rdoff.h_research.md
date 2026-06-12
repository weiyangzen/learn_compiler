# Research: sources/nasm/include/rdoff.h

## Purpose
`rdoff.h` defines constants and record layouts for NASM's RDOFF2 object format, used by RDOFF utilities and the `outrdf2.c` output module.

## Important APIs/Data Structures
- Format constants: `RDOFF2_REVISION`, `RDOFF2_SIGNATURE`, label/module limits, and `RDF_MAXSEGS`.
- Record type constants identify generic, relocation, import, global/export, DLL, BSS, segment relocation, far import, module name, and common records.
- Packed-by-convention structs include `GenericRec`, `RelocRec`, `ImportRec`, `ExportRec`, `DLLRec`, `BSSRec`, `ModRec`, and `CommonRec`.
- Symbol flags include `SYM_DATA`, `SYM_FUNCTION`, `SYM_GLOBAL`, and `SYM_IMPORT`.

## Control Flow
The header contains no executable logic. Writers populate these structs and constants to serialize RDOFF headers; readers interpret bytes according to the same layout.

## Dependencies
It assumes fixed-width integer types are available from prior includes; it does not include `compiler.h` itself.

## Integration Points
RDOFF output and utility code include this header to share on-disk record definitions. The assembler backend maps symbols, relocations, BSS, imports, and exports into these records.

## Risks
C struct padding and host endian issues are important because these are object-file layouts; implementation code must serialize deliberately rather than assuming raw struct writes are portable. Fixed maximum label/module sizes must be enforced by callers.

## Test/Build Signals
Object format tests should assemble RDOFF files with imports, exports, common symbols, relocations, BSS, and module records, then validate with RDOFF tools or binary fixtures.
