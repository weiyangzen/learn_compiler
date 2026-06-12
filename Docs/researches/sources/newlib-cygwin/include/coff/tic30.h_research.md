# Research: sources/newlib-cygwin/include/coff/tic30.h

## Purpose
`coff/tic30.h` defines the standalone COFF external-format pieces for Texas Instruments TMS320C3x objects. Unlike the newer TI COFF abstraction in `ti.h`, it directly includes generic COFF external structures and adds C30-specific magic and relocation layout.

## Important APIs/Data Structures
The header sets `L_LNNO_SIZE` to 4, includes `coff/external.h`, defines `TIC30MAGIC` and `TIC30BADMAG`, and declares `struct external_reloc` with `r_vaddr`, `r_symndx`, `r_offset`, `r_type`, and `r_stuff`. It exports `RELOC`, `RELSZ`, and relocation constants `R_TIC30_ABS16`, `R_TIC30_ABS24`, `R_TIC30_ABS32`, `R_TIC30_LDP`, and `R_TIC30_PC16`.

## Control Flow
There is no function control flow. BFD's COFF backend uses the macros while checking file magic and selecting the target relocation record size and relocation type numbers.

## Dependencies
The file depends on `coff/external.h` for standard COFF record definitions and on BFD COFF code that recognizes `RELOC`/`RELSZ` conventions.

## Integration Points
It integrates with the TMS320C30 object reader, assembler output, linker relocation howtos, and the disassembler declaration in `dis-asm.h` for C30 code inspection.

## Risks
The comment mentions Z8K even though this is a C30 header, suggesting copied historical text. The extra `r_offset` field must stay in sync with relocation howtos; treating records as generic 10-byte COFF relocations would misparse all following entries.

## Test/Build Signals
Signals are successful compilation of the TIC30 BFD target and object fixtures that validate magic rejection, 16-byte relocation records, and each listed relocation type.
