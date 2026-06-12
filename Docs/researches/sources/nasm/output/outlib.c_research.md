# Research: sources/nasm/output/outlib.c

## Purpose
`outlib.c` provides shared output-backend helpers for NASM. It normalizes output item sizes and maintains common section and symbol registries that newer backends can embed and extend.

## Important APIs/Data Structures
Public functions include `realsize()`, `ol_init()`, `ol_cleanup()`, `_ol_get_sect()`, `_ol_sect_by_name()`, `_ol_sect_by_index()`, `_ol_new_subsection()`, `ol_mkloc()`, `_ol_new_sym()`, `_ol_sym_by_name()`, and `_ol_sym_by_address()`. Important internal state includes `_ol_sect_list`, `_ol_nsects`, `ol_secthash`, `ol_sect_index_tbl`, `_ol_sym_list`, `_ol_nsyms`, and `ol_symhash`.

## Control Flow
`realsize()` maps relative-address pseudo-output types to their encoded byte widths. Section creation first checks the section hash, allocates a backend-sized section with SAA data/relocation buffers, appends it to declaration order, allocates a NASM segment index, and records the index in an RAA table. Symbol creation rejects duplicate names, copies the location, classifies imported/metasection symbols, optionally indexes them as segment references, inserts section-offset symbols into red-black trees, and appends them to global symbol order.

## Dependencies
The implementation depends on `outlib.h`, `raa.h`, NASM allocation helpers, hash tables, sequential allocation arrays, and red-black tree lookup/insert helpers. It also depends on NASM segment constants such as `SEG_ABS` and `NO_SEG`.

## Integration Points
Backends include `outlib.h` after optionally defining `O_Section`, `O_Symbol`, and `O_Reloc` to get typed wrappers around these generic records. Segment-index lookup connects assembler segment references back to sections or imported symbols. Address lookup supports backend relocation and symbol-table generation that needs the nearest symbol at or before a section offset.

## Risks
The library is global-state-based, so callers must pair initialization and cleanup correctly across output runs. Backend-specific structures must embed the common structure at the top or casts become invalid. `_ol_sym_by_address()` assumes a valid section and populated symbol tree. Subsection creation cannot revert to prior subsections, so callers must treat subsection boundaries as one-way.

## Test/Build Signals
Build signals are successful compilation of backends that include `outlib.h` with custom section/symbol types. Runtime signals include duplicate-symbol rejection, stable declared-order section and symbol lists, correct section lookup by NASM index, correct absolute/no-segment classification in `ol_mkloc()`, and nearest-symbol lookup through section red-black trees.
