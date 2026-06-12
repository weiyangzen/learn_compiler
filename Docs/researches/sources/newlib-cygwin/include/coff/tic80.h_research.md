# Research: sources/newlib-cygwin/include/coff/tic80.h

## Purpose
`coff/tic80.h` describes TI TMS320C80 COFF objects. It customizes file and section headers directly because the TIC80 format has target-id and memory-page fields that differ from generic COFF.

## Important APIs/Data Structures
The header defines `DO_NOT_DEFINE_FILHDR`, `DO_NOT_DEFINE_SCNHDR`, `L_LNNO_SIZE`, `external_filehdr`, `external_scnhdr`, `external_reloc`, `TIC80_ARCH_MAGIC`, `TIC80_TARGET_ID`, `TIC80_AOUTHDR_MAGIC`, `FILHDR`, `FILHSZ`, `SCNHDR`, `SCNHSZ`, `RELOC`, and `RELSZ`. Special sections include `.text`, `.data`, `.bss`, `.cinit`, `.const`, `.switch`, `.stack`, and `.sysmem`. Relocations cover PP and MP address forms such as `R_RELLONGX`, `R_PPBASE`, `R_PP15*`, `R_PPL*`, and `R_MPPCR*`.

## Control Flow
There are no functions. The macros guide COFF backend parsing: magic validation, 22-byte file headers, 40-byte section headers, and 12-byte relocation records.

## Dependencies
It depends on `coff/external.h` for common COFF definitions and on BFD code that honors the `DO_NOT_DEFINE_*` guards.

## Integration Points
It integrates with TIC80 assembler/linker relocation howtos, section layout code, and target disassembly via `print_insn_tic80`.

## Risks
The auxiliary-entry layout is explicitly marked as needing correlation with TI documentation, so symbol auxiliary parsing may be incomplete. Misreading `s_mempage` or using generic COFF relocation sizes would desynchronize object parsing.

## Test/Build Signals
Build signals are successful TIC80 BFD compilation and fixtures validating target id, memory page preservation, 12-byte relocations, and representative PP/MP relocation encodings.
