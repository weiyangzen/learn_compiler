# Research: sources/valgrind/none/tests/s390x/disasm-test/Makefile.am

## Purpose
This Automake file defines the s390x `disasm-test` helper program and its test distribution metadata. The helper generates instruction test cases, disassembles them, and verifies specification-exception handling against Valgrind/VEX.

## Important APIs/Data Structures
The important build variables are `EXTRA_DIST`, `noinst_HEADERS`, `noinst_PROGRAMS`, `SOURCES`, and `disasm_test_*` settings. `SOURCES` includes `main.c`, `generate.c`, `objdump.c`, `opcode.c`, `verify.c`, and `vex.c`. `disasm_test_DEPENDENCIES` and `LDADD` link against the architecture/OS-specific VEX static library.

## Control Flow
Automake includes `Makefile.tool-tests.am`, declares headers and sources, builds `disasm-test` as a non-installed program, and applies include paths for `VEX/pub` and `VEX/priv`.

## Dependencies
The target depends on the top-level Valgrind build variables, VEX headers, and `libvex-@VGCONF_ARCH_PRI@-@VGCONF_OS@.a`. It also passes `@LIB_UBSAN@` in link flags.

## Integration Points
This file is the build integration point connecting the disassembler test C sources to Valgrind's test harness and generated VEX library.

## Risks
The source list includes files not in this work item, so changes to `opcode.c`, `verify.c`, or `vex.c` can affect this target. Incorrect include paths or architecture substitutions will break the helper build.

## Test/Build Signals
Successful `make` should produce the `disasm-test` binary. Test metadata `disasm-test.vgtest` and `disasm-test.post.exp` are distributed through `EXTRA_DIST`.
