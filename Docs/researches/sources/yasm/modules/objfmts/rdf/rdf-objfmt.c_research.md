# Research: sources/yasm/modules/objfmts/rdf/rdf-objfmt.c

## Purpose
Implements Yasm output for the RDOFF/RDF object format, including RDF header records, segment layout, imports/exports, BSS reservation, library/module directives, and relocations.

## Important APIs/Data Structures
Exports `yasm_rdf_LTX_objfmt`. Key structures are `rdf_reloc`, `rdf_section_data`, `rdf_symrec_data`, string-list nodes for module/library names, `yasm_objfmt_rdf`, and `rdf_objfmt_output_info`; callbacks cover create/output/destroy/default-section/init-section/section-switch/special-symbol and directive handlers.

## Control Flow
The module creates an RDF object writer, initializes per-section segment numbers, gathers section memory/file sizes, outputs bytecode and relocation records, writes import/export/common metadata, then emits headers and section data. Section switching parses RDF segment qualifiers and maps them into internal flags and segment accounting.

## Dependencies
Depends on `util.h`, `libyasm.h`, Yasm section/symbol/bytecode traversal, integer/expression helpers, directive helpers, and little-endian write macros. It carries RDF constants and record encodings directly in the implementation.

## Integration Points
Registered as the `rdf` object format with null debug format support and NASM-style standard macros. The `library`, `module`, and RDF segment directives feed object-format-specific state consumed during output.

## Risks
Risk clusters are section flag validation, segment-number stability, absolute versus relocatable expressions, and correct emission of import/export records. RDF has compact fixed-size record encodings, so overflow or length mistakes can corrupt downstream tools.

## Test/Build Signals
The RDF Makefile/CMake entries and `rdf_test.sh` plus the RDF assembly fixtures exercise absolute symbols, external references, segments, library/module linkage, and multi-object examples.
