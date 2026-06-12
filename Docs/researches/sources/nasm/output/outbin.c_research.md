# Research: sources/nasm/output/outbin.c

## Purpose

`outbin.c` implements NASM's flat binary family: raw `bin`, Intel Hex `ith`, and Motorola S-record `srec`. It is more than a byte dumper: it supports multiple sections, real and virtual section placement, critical-expression attributes, ORG handling, relocatable intra-binary references, and optional map-file generation. The file is compiled only when `OF_BIN` is enabled.

## Important APIs and Data Structures

The exported descriptors are `of_bin`, `of_ith`, and `of_srec`. They share section parsing, output-record handling, label capture, directives, cleanup/linking, and standard macros, while choosing a different `do_output` function during initialization.

`struct Section` is the central model. It stores the section name, byte contents SAA, logical length, type flags, real placement attributes (`start`, `align`, `follows`), virtual placement attributes (`vstart`, `valign`, `vfollows`), NASM segment IDs for real and virtual section labels, label lists for map output, and list pointers used during ordering.

`struct Reloc` records deferred flat-binary fixups. It captures the byte offset inside the target section, width, section reference to add, section reference to subtract, and target section pointer.

`struct bin_label` stores label names for later lookup when writing map files. `origin` and `origin_defined` implement `ORG`. `map_control` and `rf` control map output.

## Control Flow

Initialization selects raw, Intel Hex, or S-record output and creates the default `.text` section with separate `start_index` and `vstart_index` NASM segment IDs.

At the start of each pass, `bin_secname(NULL, bits)` resets origin and placement flags, defines `section.<name>.start` and `section.<name>.vstart` labels after the first pass, marks `.text` as progbits, and returns the `.text` virtual segment ID. Named section declarations create missing sections, parse attributes after the section name, default `.data` to progbits and `.bss` to nobits, and return the virtual segment ID.

`bin_out` writes or reserves data in the selected section and queues relocations for address or PC-relative records that reference known binary sections. Unsupported external references and segment-base references are reported because raw binary output has no relocation table. Nobits sections increase length without storing bytes.

`bin_cleanup` performs the backend's main layout phase after assembly. It separates nobits and progbits sections, orders progbits sections by `follows` groups and explicit `start` groups, computes real start addresses from `ORG`, alignments, and section lengths, computes virtual starts using `vstart`, `valign`, and `vfollows`, detects overlaps and circular virtual-follow chains, applies deferred relocations into section contents, writes the selected output representation, emits a map file if requested, and frees all state.

Output is selected by `do_output`. Raw binary pads gaps and writes progbits byte streams. Intel Hex emits extended linear address records and 32-byte data chunks. S-record output chooses S1/S2/S3 address width from the highest written address and emits header, data, and closing records.

## Dependencies

The file depends on NASM's output contract (`outform.h`, `outlib.h`), diagnostics, SAA byte stores, standard scanner and expression evaluator for critical expressions, label lookup/definition for map files and section pseudo-labels, and low-level output helpers. It uses NASM pass predicates to avoid finalizing attributes or map choices too early.

## Integration Points

The descriptors register short names `bin`, `ith`, and `srec`; `ith` and `srec` set `OFMT_TEXT`. All three use `bin_stdmac`, `bin_secname`, `bin_out`, `bin_deflabel`, `bin_directive`, `bin_sectalign`, and `bin_cleanup`.

The file integrates with NASM directives through `ORG` and `map`. It integrates with labels by defining `section.<section>.start` and `.vstart` pseudo-labels and by recording user labels for optional map output. Section alignment callbacks can raise a section's real alignment.

## Risks

Most complexity is deferred to cleanup, so errors in section ordering or address calculation surface late. Mixing real and virtual attributes, especially for nobits sections, has explicit fatal cases. Circular `vfollows` references are detected only after repeated layout scans. Relocations assume target sections can be resolved by NASM segment ID; external references cannot be represented. `bin_read_attribute` mutates the section directive string while parsing expressions, so caller ownership and pass timing matter. Map generation depends on label lookup after assembly and can expose stale label lists if label recording changes.

## Test and Build Signals

Build tests should compile with `OF_BIN` and verify all three descriptors appear. Functional tests should cover `ORG`, default `.text`, `.data`, `.bss`, custom sections, `start`, `align`, `follows`, `vstart`, `valign`, `vfollows`, progbits/nobits transitions, and `sectalign`. Output tests should compare raw padding, Intel Hex checksums and address extension records, S-record type selection, map output modes, overlap diagnostics, circular `vfollows` diagnostics, unsupported external references, and relocation patching for absolute and relative section references.
