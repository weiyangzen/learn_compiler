# Research: sources/newlib-cygwin/newlib/libc/machine/aarch64/asmdefs.h

## Purpose
defines shared AArch64 assembler macros for symbol entry, alignment, CFI boundaries, platform symbol prefixes, pointer sanitization, and optional GNU property notes.

## Important APIs/Data Structures
Macros observed: `AUTIASP`, `BTI_C`, `BTI_J`, `END`, `ENTRY`, `ENTRY_ALIAS`, `ENTRY_ALIGN`, `FEATURE_1_AND`, `FEATURE_1_BTI`, `FEATURE_1_PAC`, `GNU_PROPERTY`, `L`, `PACIASP`, `PREF`, `PTR_ARG`, `SEP`, `SIZE_ARG`, `WANT_GNU_PROPERTY`, and 1 more. These macros form the local assembly ABI used by the AArch64 string and setjmp sources.

## Control Flow
All flow is preprocessor/assembler-time: platform checks choose separators and symbol prefixes, `WANT_GNU_PROPERTY` controls note emission, and `__ILP32__` enables argument sanitization macros.

## Dependencies
The assembly files include this header directly. It depends on assembler support for `.section`, `.cfi_startproc`, `.cfi_endproc`, `.type`, `.size`, and AArch64 hint instructions for BTI/PAC.

## Integration Points
Every listed AArch64 `.S` implementation uses `ENTRY`, `ENTRY_ALIAS`, `ENTRY_ALIGN`, `END`, or local-label macros from this header.

## Risks
Changing entry or CFI macros affects symbol visibility, unwinding, security-property notes, and cross-platform symbol naming for all AArch64 assembly routines.

## Test/Build Signals
Assembler builds on ELF, Darwin, Cygwin/Windows, and ILP32 configurations are the important signal; object inspection should show expected symbols, CFI, and GNU property notes when enabled.
