# Research: sources/newlib-cygwin/include/elf/avr.h

## Purpose
`elf/avr.h` defines AVR ELF machine-family flags and relocation numbers for Atmel AVR and XMEGA objects.

## Important APIs/Data Structures
The header defines `EF_AVR_MACH`, `EF_AVR_LINKRELAX_PREPARED`, machine constants `E_AVR_MACH_AVR1` through `E_AVR_MACH_AVR6` and `E_AVR_MACH_XMEGA1` through `E_AVR_MACH_XMEGA7`. `elf_avr_reloc_type` includes absolute, PC-relative, 13-bit call/jump, LDI high/low byte variants, 6-bit address forms, call, PM address forms, and linker-relaxation relocation markers.

## Control Flow
No executable code is present. Consumers mask `e_flags` for device family and use the relocation enum in assembler/linker relocation processing.

## Dependencies
It includes `elf/reloc-macros.h` and relies on ELF header flags for architecture-family and link-relaxation state.

## Integration Points
It integrates with AVR assembler relocation emission, linker relaxation, device-family compatibility checks, and program-memory addressing.

## Risks
AVR relocation names often encode byte extraction, sign handling, and program-memory scaling; collapsing them to generic absolute/PC-relative behavior will mis-link code. `EF_AVR_LINKRELAX_PREPARED` changes linker assumptions.

## Test/Build Signals
Signals include AVR/XMEGA target builds, machine-flag round trips, LDI byte relocation fixtures, call/jump relocation tests, and relaxation-prepared object links.
