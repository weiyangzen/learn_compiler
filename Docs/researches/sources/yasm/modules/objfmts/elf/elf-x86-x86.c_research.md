# Research: sources/yasm/modules/objfmts/elf/elf-x86-x86.c

## Purpose
This file implements the ELF machine handler for 32-bit i386 output. It serializes ELF32 headers and tables, maps i386 relocation forms, and supports i386 GOT/PLT/TLS WRT special symbols.

## Important APIs/Data Structures
The exported object is `elf_machine_handler_x86_x86`. Its `elf_machine_ssym` table includes `plt`, `gotoff`, `gotpc`, `got`, several TLS models, and TLS descriptor forms. Static callbacks handle relocation acceptance, 32-bit symbol table entries, section headers, REL relocation section headers, addend behavior, relocation type mapping, relocation output, and ELF header output.

## Control Flow
Generic output calls this handler for `arch=x86`, `machine=x86`, 32-bit ELF. Unlike AMD64/x32, i386 uses `.rel` relocations, so addends remain in section data. A special case adjusts `_GLOBAL_OFFSET_TABLE_` PC-relative addends with the expression offset. Relocation mapping chooses WRT-specific relocation numbers, GOTPC, PC-relative 8/16/32-bit forms, or absolute 8/16/32-bit forms.

## Dependencies
The file depends on `util.h`, `libyasm.h`, `elf.h`, and `elf-machine.h`. It consumes i386 relocation constants from `elf.h` and emits little-endian ELF32 structures.

## Integration Points
`elf.c` registers this handler in the machine handler table. `elf-objfmt.c` delegates i386-specific relocation and header writing through the vtable. Generic ELF tests in `tests/Makefile.inc` cover i386 object behavior.

## Risks
The `.rel` addend model means section bytes and relocation entries jointly represent the relocation; this differs from the `.rela` AMD64/x32 paths. `gotpc` uses `ELF_SSYM_CURPOS_ADJUST`, so current-position offset handling must stay consistent with `elf_objfmt_output_value()`. TLS WRT relocations force target symbols to `STT_TLS`.

## Test/Build Signals
Build fragments include this source in the ELF module. Test signals include generic ELF relocation, GOT, PLT, symbol, and current-position tests declared by `elf/tests/Makefile.inc`.
