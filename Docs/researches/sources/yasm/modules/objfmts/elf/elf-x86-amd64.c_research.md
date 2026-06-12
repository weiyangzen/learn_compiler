# Research: sources/yasm/modules/objfmts/elf/elf-x86-amd64.c

## Purpose
This file implements the ELF machine handler for x86-64 AMD64 output. It provides 64-bit ELF class serialization, RELA relocation records, AMD64 relocation type mapping, and AMD64 WRT special-symbol support.

## Important APIs/Data Structures
The exported integration object is `elf_machine_handler_x86_amd64`. Its special symbols include `pltoff`, `plt`, `gotplt`, `gotoff`, `gotpcrel`, `got`, TLS forms such as `tlsgd`, `tlsld`, `gottpoff`, `tpoff`, `dtpoff`, and TLS descriptor forms. Static callbacks implement relocation acceptance, symbol table entry writing, section header writing, RELA section header writing, addend extraction, relocation type mapping, relocation record writing, and ELF header writing.

## Control Flow
Generic ELF output calls this handler after `elf_set_arch()` selects `arch=x86`, `machine=amd64`, and 64-bit output. Relocation values with WRT symbols must match the special symbol's declared size. RELA handling copies the encoded value into `reloc->addend` and zeroes the section contents. Relocation mapping chooses WRT-specific types, GOTPC types for `_GLOBAL_OFFSET_TABLE_`, PC-relative types, or absolute-size types.

## Dependencies
The file depends on `util.h`, `libyasm.h`, `elf.h`, and `elf-machine.h`. It uses relocation enum values and ELF constants from `elf.h`, plus write helpers from `elf-machine.h`.

## Integration Points
`elf.c` lists this handler in the selectable machine table. `elf-objfmt.c` creates relocations and asks this handler to serialize section headers, symbol entries, relocation entries, and the ELF header. AMD64 tests in the listed `tests/amd64` directory exercise RIP-relative addressing, GOTPCREL, PLT/GOT WRT forms, and repeated fixups.

## Risks
TLS WRT relocations mutate the target symbol type to `STT_TLS`, which is required by linkers but makes relocation mapping affect symbol-table output. PC-relative `..got` is promoted to `R_X86_64_GOTPCREL`. The writer uses 64-bit RELA records and must keep addend handling synchronized with section data zeroing.

## Test/Build Signals
The handler is compiled through both ELF build fragments. Strong test signals are `elf_amd64_test.sh` and its byte fixtures, especially `elf-rip.asm`, `gotpcrel.asm`, `multiplefixup.asm`, and `elfso64.asm`.
