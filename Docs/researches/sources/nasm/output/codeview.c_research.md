# Research: sources/nasm/output/codeview.c

## Purpose
Implements CodeView 8+ debug information generation for NASM COFF/PE output, producing `.debug$S` and `.debug$T` sections.

## Important APIs/Data Structures
Exports `df_cv8` with debug-format callbacks. Core structures are `source_file`, `linepair`, `cv8_symbol`, and `cv8_state`; storage uses `SAA`, file lookup uses `hash_table`, and source hashing uses `MD5_CTX`.

## Control Flow
Initialization creates debug sections and state. Line callbacks register executable-section source lines; label callbacks collect symbols and infer sizes; type callbacks annotate the last symbol. Cleanup canonicalizes output path, builds symbol/type tables, registers COFF relocations, writes filename/source/line/symbol records, and frees state.

## Dependencies
Depends on NASM core/debug/output headers, `saa`, `hashtbl`, `outlib`, `pecoff`, `md5`, `nasm_realpath`, and PE/COFF section/relocation globals such as `coff_sects`, `coff_syms`, `win32`, and `win64`.

## Integration Points
Selected by `-gcv8`/CodeView debug format with COFF-like outputs. It appends CodeView data into COFF sections and registers relocations against code/data symbols and sections.

## Risks
Relocation registration searches section and symbol tables by name and panics if a symbol is not registered. Source MD5 failures produce degraded debug info. Size inference from consecutive labels is approximate.

## Test/Build Signals
Assemble COFF/Win32/Win64 objects with `-gcv8`, then inspect `.debug$S`, `.debug$T`, relocations, line records, and source MD5s with a COFF/PDB-aware tool.
