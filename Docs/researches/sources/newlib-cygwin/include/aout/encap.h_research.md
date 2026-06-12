# Research: sources/newlib-cygwin/include/aout/encap.h

## Purpose
This obsolete header describes a scheme for encapsulating BSD a.out content inside a COFF header so kernels that expect COFF can execute the resulting file. It defines enough COFF structure to locate the embedded BSD header and adjust a.out address calculations.

## Important APIs/Data Structures
`N_FLAGS_COFF_ENCAPSULATE` marks an a.out header as COFF-encapsulated. `struct coffheader` models the outer COFF file header, optional a.out header fields, and three section headers. `COFF_MAGIC_I386` and `COFF_MAGIC_M68K` describe known outer magic values. `HEADER_OFFSET(f)` and `HEADER_SEEK(f)` help file readers skip the COFF wrapper when `COFF_MAGIC` is defined. The header also overrides `_N_HDROFF`, `N_TXTADDR`, `SEGMENT_SIZE`, and `N_DATADDR`.

## Control Flow
The only runtime-like behavior is in macro form. `HEADER_OFFSET(f)` reads a short from the current file position, rewinds it, and returns `sizeof(struct coffheader)` if the short matches `COFF_MAGIC`; otherwise it returns zero. Address macros branch on whether `N_FLAGS(x)` contains `N_FLAGS_COFF_ENCAPSULATE`.

## Dependencies
It depends on stdio-style `fread` and `fseek` for the header offset macros, generic a.out macros such as `N_FLAGS`, and a `struct exec` definition from the surrounding a.out implementation.

## Integration Points
This header is meant to be included by tools that need to read or produce COFF-encapsulated a.out files. It interacts directly with generic a.out header offset, text address, and data address calculations.

## Risks
The file is explicitly marked obsolete. `HEADER_OFFSET` uses a global temporary `short __header_offset_temp`, which is not thread-safe and is awkward in headers. `COFF_MAGIC` is target-specific, so one build cannot transparently handle multiple encapsulation architectures.

## Test/Build Signals
Tests should cover both encapsulated and non-encapsulated files, verifying that the embedded BSD header is found and that text/data addresses match the wrapper size. Compilation should be checked in configurations with and without `COFF_MAGIC` defined.
