# Research: sources/yasm/modules/objfmts/elf/CMakeLists.txt

## Purpose
This CMake fragment registers the ELF object-format implementation and its supported format aliases for CMake builds.

## Important APIs/Data Structures
The build API is `YASM_ADD_MODULE(objfmt_elf ...)`, with sources `elf.c`, `elf-objfmt.c`, `elf-x86-x86.c`, `elf-x86-amd64.c`, and `elf-x86-x32.c`. It also appends `objfmt_elf32`, `objfmt_elf64`, and `objfmt_elfx32` to `YASM_MODULES`.

## Control Flow
At CMake configuration time, the common ELF module source set is declared once and the bitness-specific module names are added to the module list. Runtime dispatch is handled by the module descriptors in `elf-objfmt.c`.

## Dependencies
This file depends on the project CMake macro `YASM_ADD_MODULE` and the ELF source files listed in the fragment. Header dependencies such as `elf.h` and `elf-machine.h` are pulled through the C sources rather than listed here.

## Integration Points
The fragment connects CMake builds to the module descriptors `yasm_elf_LTX_objfmt`, `yasm_elf32_LTX_objfmt`, `yasm_elf64_LTX_objfmt`, and `yasm_elfx32_LTX_objfmt`.

## Risks
The module aliases share one compiled source set, so omissions in the source list affect all ELF variants. This file also needs to remain consistent with `Makefile.inc`, which includes the same implementation plus tests.

## Test/Build Signals
A successful CMake build should expose `elf`, `elf32`, `elf64`, and `elfx32` object-format module names. Tests are not declared in this file.
