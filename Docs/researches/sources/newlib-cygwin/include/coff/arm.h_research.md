# Research: sources/newlib-cygwin/include/coff/arm.h

## Purpose
`coff/arm.h` defines ARM COFF and ARM PE/COFF target details. It supplies ARM file flags, magic numbers, PE defaults, section aliases, relocation record formats, and the ARM note section name.

## Important APIs/Data Structures
Important macros include `COFFARM`, `F_INTERWORK`, `F_APCS_FLOAT`, `F_PIC`, `F_APCS_26`, `F_SOFT_FLOAT`, `F_VFP_FLOAT`, `F_ARM_ARCHITECTURE_MASK`, `ARMMAGIC`, `ARMPEMAGIC`, `THUMBPEMAGIC`, `ARMV7PEMAGIC`, `ARMBADMAG`, `NT_SECTION_ALIGNMENT`, and `_LIT`. The main structure is `external_reloc`, with PE and non-PE variants and corresponding `RELSZ`.

## Control Flow
The header configures generic COFF with 2-byte line numbers and COMDAT aux fields, then defines ARM flags and magic checks. BFD readers use `COFF_WITH_PE` to select the 10-byte PE relocation format or the 14-byte COFF format with an offset field.

## Dependencies
It includes `coff/external.h` and depends on `COFF_WITH_PE` to select PE behavior. PE defaults are coordinated with shared PE constants in other COFF/PE headers.

## Integration Points
ARM assemblers, linkers, and BFD readers use the file flags to describe interworking, APCS, PIC, architecture level, and floating-point ABI. PE/COFF paths integrate with Windows CE or NT-style ARM targets through the PE machine magic values.

## Risks
Some file flags are conditionally redefined for different object dialects, so code must interpret them in the right configuration. The comment notes `ARMMAGIC` was invented, signaling compatibility sensitivity. Relocation size differs between PE and non-PE builds.

## Test/Build Signals
Tests should cover ARM COFF and ARM/Thumb/ARMv7 PE magic recognition, correct `RELSZ` under `COFF_WITH_PE`, object flags for interworking and floating-point ABI, and `.rdata`/`.note` section handling.
