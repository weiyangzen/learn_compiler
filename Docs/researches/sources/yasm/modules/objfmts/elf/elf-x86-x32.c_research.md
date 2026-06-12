# Research: sources/yasm/modules/objfmts/elf/elf-x86-x32.c

## Purpose
This file implements the ELF machine handler for the x32 ABI: x86-64 machine semantics with ELFCLASS32-sized headers, symbols, section headers, and RELA relocation records.

## Important APIs/Data Structures
The exported handler is `elf_machine_handler_x86_x32`. It uses special symbols for `plt`, `gotpcrel`, `got`, TLS access models, and TLS descriptor relocations. The handler advertises `.rela` relocation sections, 32-bit symbol and section header sizes, 32-bit RELA records, `EM_X86_64` as the ELF machine, and 32-bit output sizes.

## Control Flow
When selected, the handler accepts WRT relocations only when value size matches the special-symbol size, and otherwise accepts power-of-two 8/16/32-bit relocations. Addends are copied into `reloc->addend` and zeroed in section data. Relocation mapping follows AMD64 relocation numbers but rejects 64-bit GOT-symbol relocation output for x32.

## Dependencies
The file depends on `util.h`, `libyasm.h`, `elf.h`, and `elf-machine.h`. It uses x86-64 relocation enum values and ELF32 table-writing macros.

## Integration Points
`elf.c` can select x32 explicitly or when 32-bit ELF output is requested for an AMD64 machine. `elf-objfmt.c` relies on this handler to emit ELFCLASS32 headers while still identifying the machine as `EM_X86_64`.

## Risks
x32 is easy to confuse with i386 because many table sizes are 32-bit, but relocation numbers and machine ID come from x86-64. The explicit internal error for 64-bit GOT-symbol relocation is an important guard. TLS relocation mapping also mutates symbols to `STT_TLS`.

## Test/Build Signals
The Makefile includes x32 test makefiles from the broader ELF test tree. Within the listed files, build registration through `CMakeLists.txt` and `Makefile.inc` is the main signal. Relocation-heavy tests should confirm ELFCLASS32 plus `EM_X86_64` output.
