# Research: sources/nasm/output/outas86.c

## Purpose

`outas86.c` implements NASM's `as86` output backend for Linux as86/bin86/dev86 object files. It translates NASM output callbacks into as86 object records with fixed text, data, and bss sections, a compact symbol table, a string table, and relocation-piece streams. The file is compiled only when `OF_AS86` is enabled and exports one `struct ofmt`, `of_as86`.

## Important APIs and Data Structures

The backend's public surface is the `of_as86` descriptor. NASM calls `as86_init`, `as86_out`, `as86_deflabel`, `as86_section_names`, and `as86_cleanup` through that descriptor.

`struct Section` tracks one initialized output section. It owns an SAA byte buffer, length counters, NASM segment index, and a linked list of `struct Piece` entries. Only `.text` and `.data` have byte buffers; `.bss` is represented by `bsslen` and `bssindex`.

`struct Piece` is the as86 emission plan. Type `0` means absolute data, type `1` means segment relocation, and type `2` means symbol relocation. Pieces record offsets, relocation/data width, target section or symbol number, and whether the relocation is relative.

`struct Symbol` records string-table position, as86 flags, section code, and symbol value or common size. `syms` stores symbols in an SAA, `strs` stores names, and `bsym` maps NASM external segment numbers back to symbol-table indices.

## Control Flow

Initialization creates SAA stores for `.text`, `.data`, symbols, and strings, allocates NASM segment IDs for `.text`, `.data`, and `.bss`, creates the external-symbol RAA, and adds the module name to the string table.

Section selection is intentionally narrow. A null section request establishes 16-bit `.text`; named sections accept only `.text`, `.data`, and `.bss`. Other section names return `NO_SEG`.

Labels are appended to the symbol SAA. `..start` is accepted as the entry symbol, unknown NASM special symbols are rejected, global symbols become exports unless they are imports, and common symbols are treated as imported/common-style entries. References to external NASM segments are recorded in `bsym`.

`as86_out` maps NASM's legacy output records into section bytes and relocation pieces. Raw bytes and reserved initialized-section space become absolute pieces. Address and relative-address records become relocation pieces when they target a known segment or external symbol. BSS accepts only reservation; initialized BSS data is ignored after increasing `bsslen`.

Cleanup is the write phase. `as86_write` finalizes symbol sizes and flags, folds BSS into data for symbol and relocation purposes, writes the as86 header, symbol table, string table, text and data piece streams, optional BSS reservation record, and a termination byte. It then frees all SAA, RAA, and piece-list state.

## Dependencies

This file depends on NASM core headers for the `ofmt` contract, diagnostics, segment allocation, and output record definitions. `saa` supplies append/read byte stores; `raa` maps external NASM segment numbers to symbol indices. `outlib` supplies legacy output decoding and null backend helpers. Endian writers such as `fwriteint16_t`, `fwriteint32_t`, `WRITELONG`, and `nasm_write` perform object serialization.

## Integration Points

`of_as86` registers the short name `as86`, `.o` extension, 32-bit maximum address width, no debug format support, `as86_stdmac`, and null helpers for reset, alignment, segment base, directives, and pragmas.

The backend consumes NASM section IDs allocated with `seg_alloc`, symbol definitions passed through `deflabel`, and output records passed through `out`. It integrates with the assembler's special-symbol convention by accepting `..start` and rejecting other `..` names except NASM-internal local forms.

## Risks

The format supports only the three fixed sections and no `WRT`, so code assuming richer object semantics will degrade to warnings or nonfatal errors. BSS is folded into data at write time, making section-size and relocation adjustments easy to break if data lengths are changed elsewhere. The relocation encoding has small-width special cases and depends on `as86_reloc_size` state; incorrect piece ordering or piece merging can produce invalid record streams. Address widths are effectively limited to 32-bit values despite NASM using wider internal offsets.

## Test and Build Signals

Build coverage should compile with `OF_AS86` enabled and confirm `of_as86` is present in the output format list. Behavioral tests should assemble `.text`, `.data`, and `.bss` inputs, `..start`, local and global labels, external references, relative 16-bit and 32-bit references, and initialized BSS warnings. Binary checks should inspect the as86 header, symbol flags, string table offsets, relocation records, and BSS append records for small and large section sizes.
