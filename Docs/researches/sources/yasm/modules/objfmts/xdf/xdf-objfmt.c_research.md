# Research: sources/yasm/modules/objfmts/xdf/xdf-objfmt.c

## Purpose
Implements Yasm output for the XDF object format, including XDF file headers, section headers, symbol/string tables, relocations, and XDF section attributes such as absolute, virtual, BSS, flat, use16/use32/use64, and alignment.

## Important APIs/Data Structures
Exports `yasm_xdf_LTX_objfmt`. Important structures are `xdf_reloc`, `xdf_section_data`, `xdf_symrec_data`, `yasm_objfmt_xdf`, and `xdf_objfmt_output_info`; callbacks include object creation/output/destruction, default section creation, section initialization, section switching, and special-symbol lookup.

## Control Flow
Creation accepts the x86 architecture, section initialization assigns parse section numbers and section symbols, and output reserves header space, counts symbols, writes symbol/string tables, emits section contents and relocations, then seeks back to write the file and section headers.

## Dependencies
Depends on `util.h`, `libyasm.h`, Yasm object traversal, bytecode output helpers, expression/intnum handling, directive helper parsing, and little-endian write macros. XDF constants and flag values are local to this module.

## Integration Points
Registered as the `xdf` object format with the null debug format. The section-switch callback is the main parser-facing integration point for XDF-specific section parameters.

## Risks
The writer rejects common variables and alignments over 4096; callers must surface those diagnostics correctly. Relocation emission relies on symbol data attached during symbol counting, so traversal ordering and visibility filtering are sensitive.

## Test/Build Signals
The XDF CMake/Makefile entries and `xdf_test.sh` fixtures exercise long output, section declarations, virtual/absolute sections, protection flags, and overdefinition/error cases.
