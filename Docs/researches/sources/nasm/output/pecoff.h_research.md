# Research: sources/nasm/output/pecoff.h

## Purpose
`pecoff.h` centralizes PE/COFF constants and shared COFF data structures for NASM output backends. It mirrors Microsoft PE/COFF machine types, section flags, relocation kinds, symbol metadata, debug constants, import metadata, and base relocation values.

## Important APIs/Data Structures
The file defines macro families for `IMAGE_FILE_MACHINE_*`, `IMAGE_FILE_*`, `IMAGE_SUBSYSTEM_*`, `IMAGE_DLL_CHARACTERISTICS_*`, `IMAGE_SCN_*`, architecture-specific `IMAGE_REL_*` relocation types, `IMAGE_SYM_*` symbol values/classes/types, COMDAT selection values, certificate/debug/base-relocation constants, and import type/name constants. Shared structures are `coff_Section`, `coff_Reloc`, `coff_Symbol`, and `coff_DebugInfo`, plus externs for COFF section/symbol/string state and `coff_make_section()`.

## Control Flow
This header has no executable control flow. Its constants drive other backends' control flow when they classify sections, choose relocation codes, serialize symbols, and build debug/import records.

## Dependencies
The header assumes NASM definitions for `SAA`, `FILENAME_MAX`, integer types, and booleans from included build context. It does not include those headers directly in the visible excerpt, so includers must provide them before or through surrounding backend headers.

## Integration Points
COFF/Win32/Win64-style output code includes this header to share section, relocation, symbol, string-table, and debug-info layout. The extern declarations expose common backend globals such as `coff_sects`, `coff_syms`, `coff_strs`, `win32`, `win64`, `coff_infile`, and `coff_outfile`.

## Risks
This file is a constants contract: incorrect numeric values corrupt object files even if the C code compiles. Some visible macro names contain spacing anomalies in their identifiers, which would need scrutiny if those particular constants are used. Structure fields encode object-file layout assumptions and must stay synchronized with writer logic.

## Test/Build Signals
Signals include successful compilation of PE/COFF backends, object files with expected machine/section/relocation/symbol constants, correct COMDAT and import encodings, and validation by external tools such as dumpbin, objdump, llvm-readobj, or linkers for Win32/Win64 output.
