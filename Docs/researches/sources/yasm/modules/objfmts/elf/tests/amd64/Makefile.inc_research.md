# Research: sources/yasm/modules/objfmts/elf/tests/amd64/Makefile.inc

## Purpose
This Makefile fragment registers AMD64-specific ELF tests and fixtures.

## Important APIs/Data Structures
It appends `modules/objfmts/elf/tests/amd64/elf_amd64_test.sh` to `TESTS` and adds the AMD64 `.asm` and `.hex` fixtures for `elf-rip`, `elfso64`, `gotpcrel`, and `multiplefixup` to `EXTRA_DIST`.

## Control Flow
At include time, the test script and fixtures are added to the make variables. Runtime behavior is in `elf_amd64_test.sh`.

## Dependencies
The file depends on the parent make/test harness variables and the fixture files in the same directory. It is included by `elf/tests/Makefile.inc`.

## Integration Points
These tests target `elf-x86-amd64.c` behavior through the `elf-amd64` object-format path. They focus on RIP-relative addressing, GOT/GOTPCREL behavior, WRT relocation forms, and repeated relocation fixups.

## Risks
The makefile assumes each `.asm` has a matching `.hex` expected output. Fixture drift or renaming will break distribution and test execution.

## Test/Build Signals
The key signal is `elf_amd64_test.sh` being present in `TESTS`; successful execution indicates AMD64 ELF output still matches the expected byte fixtures.
