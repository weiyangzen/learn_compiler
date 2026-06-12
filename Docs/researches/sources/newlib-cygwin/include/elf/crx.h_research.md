# Research: sources/newlib-cygwin/include/elf/crx.h

## Purpose
`elf/crx.h` defines CompactRISC CRX ELF relocation numbers for BFD.

## Important APIs/Data Structures
The header declares `elf_crx_reloc_type` with entries for no relocation, register-relative, absolute, numeric, relative branch/displacement, switch-table, 32-bit, and GNU vtable relocations, ending at `R_CRX_MAX`.

## Control Flow
No functions are present. The relocation list is expanded by `elf/reloc-macros.h`, and CRX backends use the enum to choose relocation howtos.

## Dependencies
It includes `elf/reloc-macros.h` and relies on CRX target code for the actual relocation bitfield logic.

## Integration Points
It integrates CRX assembler relocation emission, BFD object parsing, linker relocation application, and vtable relocation support.

## Risks
CRX relocation names encode instruction field sizes and relative semantics; using a nearby-looking relocation can silently encode the wrong bits or overflow policy.

## Test/Build Signals
Useful signals include CRX target builds, relocation enum checks, switch-table relocation fixtures, and vtable relocation tests.
