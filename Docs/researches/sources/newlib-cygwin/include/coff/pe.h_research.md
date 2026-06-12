# Research: sources/newlib-cygwin/include/coff/pe.h

## Purpose
`coff/pe.h` defines Portable Executable and PEI/PE+ constants and external structures layered on COFF. It covers section flags, alignment encoding, COMDAT selection, machine/subsystem IDs, DOS/NT headers, PE optional headers, import/weak constants, and x86-64 unwind metadata.

## Important APIs/Data Structures
Important macro groups include `IMAGE_SCN_*`, `COFF_ENCODE_ALIGNMENT`, `IMAGE_COMDAT_SELECT_*`, `IMAGE_FILE_MACHINE_*`, `IMAGE_SUBSYSTEM_*`, `DOSMAGIC`, `NT_SIGNATURE`, import constants, weak external search constants, `UWOP_*`, `UNW_FLAG_*`, and PEX64 offset/accessor helpers. Key structures include `external_PEI_DOS_hdr`, `external_PEI_IMAGE_hdr`, `external_PEI_filehdr`, PE optional header typedefs, `pex64_runtime_function`, `external_pex64_runtime_function`, `pex64_unwind_code`, `pex64_unwind_info`, and scope-table entries.

## Control Flow
PE readers first recognize DOS and NT signatures, parse the PEI file header and optional header, then interpret section flags and data directories. For x86-64 exception data, runtime function entries point to unwind information, whose flags and code counts determine where handlers and scope entries are located.

## Dependencies
The file relies on COFF external record conventions and BFD byte arrays. It is shared by PE/COFF target headers such as i386, ARM, MIPS PE, MCore, PowerPC, SH, and IA-64.

## Integration Points
PE BFD backends use this header for Windows executables, DLLs, import libraries, COMDAT sections, weak externals, and x86-64 unwinding. Linkers use the alignment and section flag macros when laying out images and object sections.

## Risks
Some machine constants are duplicated, such as `IMAGE_FILE_MACHINE_AMD64`. PE32 and PE32+ optional headers differ in size and field widths. x86-64 unwind offsets depend on even/odd unwind-code counts, so incorrect offset macros corrupt exception handling metadata.

## Test/Build Signals
Tests should parse PE32 and PE32+ samples, verify DOS/NT signatures, inspect section alignment encoding, COMDAT selection aux data, import/weak externals, data-directory counts, and x86-64 `.pdata`/`.xdata` unwind records including chained functions and scope tables.
