# Research: sources/newlib-cygwin/include/elf/tilegx.h

## Purpose
Defines the Tile-Gx ELF relocation namespace for BFD/binutils consumers. The header is an ABI contract: assemblers, linkers, object readers, and dynamic relocation logic must agree on the numeric `R_TILEGX_*` values emitted into ELF relocation records.

## Important APIs/Data Structures
The only public data structure is the `elf_tilegx_reloc_type` enum generated through `START_RELOC_NUMBERS`, `RELOC_NUMBER`, and `END_RELOC_NUMBERS`. It covers absolute and PC-relative integer relocations, halfword synthesis relocations (`HW0` through `HW3` and `_LAST` variants), branch/jump offsets, instruction-slot immediates (`X0`, `Y0`, `X1`, `Y1`), GOT/PLT relocations, TLS relocations, and GNU C++ vtable markers.

## Control Flow
There is no executable control flow. Inclusion expands relocation macros from `elf/reloc-macros.h` into an enum, and downstream code switches on those relocation numbers while reading, writing, or applying ELF relocations.

## Dependencies
Depends on `elf/reloc-macros.h` and on the common ELF relocation encoding used by BFD. Consumers also need Tile-Gx opcode knowledge to interpret slot-specific relocation forms.

## Integration Points
Integrated by BFD ELF back ends, GAS relocation emission, linker relaxation/fixup code, and dynamic-loader logic for `COPY`, `GLOB_DAT`, `JMP_SLOT`, `RELATIVE`, and TLS dynamic relocations.

## Risks
The numeric assignments are ABI-stable. Reordering, filling reserved holes incorrectly, or confusing Tile-Gx slot-specific forms can silently corrupt object compatibility. TLS and PLT variants are especially sensitive because static and dynamic linkers must agree.

## Test/Build Signals
Useful signals are successful compilation of ELF/BFD consumers, assembler/linker tests that emit every `R_TILEGX_*` relocation class, readelf/objdump decoding, and dynamic-link/TLS tests for Tile-Gx objects.
