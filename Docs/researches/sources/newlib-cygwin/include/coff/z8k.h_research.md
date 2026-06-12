# Research: sources/newlib-cygwin/include/coff/z8k.h

## Purpose
`coff/z8k.h` defines COFF constants for Zilog Z8001 and Z8002 objects. It uses a shared Z8K magic value plus file-flag machine bits for segmented and non-segmented variants and exposes relocation record layout.

## Important APIs/Data Structures
The key macros are `L_LNNO_SIZE`, `F_Z8001`, `F_Z8002`, `F_MACHMASK`, `Z8KMAGIC`, and `Z8KBADMAG`. `struct external_reloc` contains `r_vaddr`, `r_symndx`, `r_offset`, `r_type`, and `r_stuff`, with `RELOC` and `RELSZ` defining 16-byte relocation entries.

## Control Flow
No functions are defined. COFF target code uses the magic predicate to accept Z8K objects and the relocation structure to parse entries with explicit offsets.

## Dependencies
It depends on `coff/external.h`, BFD COFF parsing conventions, and target relocation howto code for the Z8001/Z8002 address models.

## Integration Points
The header ties BFD object recognition to the Z8K assembler/linker and to disassembly entry points `print_insn_z8001` and `print_insn_z8002` declared elsewhere.

## Risks
Segmented Z8001 and non-segmented Z8002 have different address assumptions encoded in `F_Z8001` and `F_Z8002`; ignoring those flags can produce invalid relocation interpretation. The offset-bearing relocation record must not be collapsed to generic COFF form.

## Test/Build Signals
Useful checks include `Z8KMAGIC` recognition, `F_Z8001`/`F_Z8002` machine-flag handling, 16-byte relocation record parsing, and relocation fixtures covering segmented-address offsets.
