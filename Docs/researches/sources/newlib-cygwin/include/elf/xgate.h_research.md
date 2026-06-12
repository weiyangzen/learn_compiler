# Research: sources/newlib-cygwin/include/elf/xgate.h

## Purpose
Defines XGATE ELF relocation numbers and processor-specific ELF flags. It documents the ABI-level constants needed by BFD, GAS, linkers, and debuggers for XGATE objects.

## Important APIs/Data Structures
`elf_xgate_reloc_type` includes direct, PC-relative, 24-bit, low-16, global-page, immediate-field, GNU vtable, and linker-relaxation marker relocations. Public flags include `EF_XGATE_ABI`, `E_XGATE_I32`, `E_XGATE_F64`, `EF_XGATE_MACH_MASK`, `EF_XGATE_MACH`, `E_M68HCS12X_GLOBAL`, and `STO_XGATE_INTERRUPT`.

## Control Flow
There is no local control flow. Relocation constants are consumed by assembler/linker switch tables; `STO_XGATE_INTERRUPT` is consumed by debug/unwind logic that interprets interrupt-handler frames differently.

## Dependencies
Depends on `elf/reloc-macros.h` and generic ELF `e_flags`/`st_other` fields.

## Integration Points
Integrated by XGATE relocation emission, linker relaxation grouping, machine/ABI compatibility checks, and debugger stack-frame handling for interrupt handlers.

## Risks
Relaxation marker relocations are not ordinary fixups; treating them as data relocations can corrupt code layout. ABI and interrupt flags must be preserved across object transformations.

## Test/Build Signals
Signals include assembler/linker tests for PC-relative/immediate relocations, relaxation tests for `R_XGATE_RL_*`, ELF flag compatibility tests, and debugger tests for interrupt-frame metadata.
