# Research: sources/yasm/modules/objfmts/elf/Makefile.inc

## Purpose
This Makefile fragment registers ELF object-format sources, module names, and test includes for Makefile-based builds.

## Important APIs/Data Structures
The fragment appends implementation and header files to `libyasm_a_SOURCES`, adds `objfmt_elf`, `objfmt_elf32`, `objfmt_elf64`, and `objfmt_elfx32` to `YASM_MODULES`, adds the ELF tests makefile to `EXTRA_DIST`, and includes `modules/objfmts/elf/tests/Makefile.inc`.

## Control Flow
At include time, the fragment contributes source files and then recursively includes the test makefile. There is no runtime behavior in this file.

## Dependencies
The listed source dependencies are `elf.c`, `elf.h`, `elf-objfmt.c`, `elf-machine.h`, `elf-x86-x86.c`, `elf-x86-amd64.c`, and `elf-x86-x32.c`. It depends on parent make variables for compilation, distribution packaging, and test collection.

## Integration Points
This file connects the ELF runtime modules to the static library and pulls the ELF test suite into the build metadata. It is the Makefile counterpart to `CMakeLists.txt`.

## Risks
Build metadata is duplicated with CMake. If a source file or module alias is added in one build system but not the other, different users can get different ELF support. Test inclusion also depends on relative paths remaining stable.

## Test/Build Signals
The immediate build signal is that all ELF implementation files are included in `libyasm_a_SOURCES` and all ELF module names are present in `YASM_MODULES`. The fragment also triggers the test declarations in `elf/tests/Makefile.inc`.
