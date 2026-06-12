# Research: sources/uclibc-ng/libc/string/sparc/_glibc_inc.h

## Purpose
Provides glibc-compatible assembler macros so imported SPARC assembly files can be used in uClibc without source modification.

## Important APIs/Data Structures
Defines `ENTRY_ALIGN based on __WORDSIZE`, `ENTRY(sym) for global function labels`, `LOC(sym) for local labels`, `and END(sym)` for function sizing.

## Control Flow
Preprocessor logic includes `<features.h>` and `<bits/wordsize.h>`, picks alignment for 32-bit versus 64-bit SPARC, and expands macros at assembly time.

## Dependencies
Depends on uClibc feature and word-size headers. It is included by top-level SPARC assembly selector wrappers before they include the actual SPARC32/SPARC64 implementation.

## Integration Points
This header is the compatibility layer between uClibc build conventions and glibc-origin SPARC string assembly.

## Risks
Incorrect alignment or macro expansion can break symbol visibility, function boundaries, or assembler syntax across SPARC variants.

## Test/Build Signals
Build signal is successful assembly of the SPARC string sources using `ENTRY`/`END`. Object inspection should show global function symbols with expected sizes.
