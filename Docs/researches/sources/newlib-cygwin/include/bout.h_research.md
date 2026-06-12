# Research: sources/newlib-cygwin/include/bout.h

## Purpose
`bout.h` defines the i80960 `b.out` object-file format, a modified a.out-style format used by GNU tools targeting i960 cross-development. It specifies external file headers, symbol records, relocation records, magic numbers, and offset/address macros.

## Important APIs/Data Structures
Key structures are `struct external_exec`, `struct nlist`, and `struct relocation_info`. Important macros include `BMAGIC`, `N_BADMAG`, `N_TXTOFF`, `N_DATOFF`, `N_TROFF`, `N_DROFF`, `N_SYMOFF`, `N_STROFF`, `N_DATADDR`, `N_TXTADDR`, symbol type constants such as `N_UNDF`, `N_TEXT`, `N_DATA`, `N_BSS`, and relocation aliases such as `b_out_relocation_info`.

## Control Flow
Object readers validate `a_info` against `BMAGIC`, then use the offset macros to locate text, data, relocation tables, symbols, and strings in order. Linkers and debuggers interpret `nlist` entries by symbol type and class, and relocation readers consume `relocation_info` records to patch section contents.

## Dependencies
The header is self-contained at the declaration level but assumes consumers have internal host-to-target byte conversion logic. The comments document a historical transition from host-order headers to BFD-managed byte ordering.

## Integration Points
This header integrates with BFD backends for b.out/i960, assemblers producing b.out, linkers computing segment offsets, and debuggers consuming i960 symbol and relocation information. The `N_CALLNAME` and `N_BALNAME` helpers support i960-specific call naming conventions.

## Risks
The format mixes historical a.out concepts with i960-specific load and alignment fields. Offset macros assume the exact serialized layout and byte counts. Symbol and relocation fields use native C integer types in internal structures, so conversion code must avoid host-size and endian assumptions.

## Test/Build Signals
Useful tests include assembling and linking a simple i960 object, validating every offset macro against serialized file positions, round-tripping symbols and relocation records, and checking both text/data load addresses and string-table offsets in generated files.
