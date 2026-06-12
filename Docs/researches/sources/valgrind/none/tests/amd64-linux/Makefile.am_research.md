# Research: sources/valgrind/none/tests/amd64-linux/Makefile.am

## Purpose
Defines AMD64 Linux-specific Nulgrind tests.

## Important APIs/Data Structures
The Automake file lists `filter_stderr` as a distributed script, distributes `.vgtest` and expected output files for `bug345887`, `cet_nops_fs`, `cet_nops_gs`, and `map_32bits`, and declares those names in `check_PROGRAMS`.

## Control Flow
The file includes `Makefile.tool-tests.am`, registers the Linux AMD64 tests, and appends 64-bit compile/assembly flags to C, C++, and assembler flags.

## Dependencies
Depends on Valgrind's test makefile framework, `@FLAG_M64@`, Linux AMD64 system behavior, and local test sources.

## Integration Points
Selected by the top-level Nulgrind test makefile when `VGCONF_PLATFORMS_INCLUDE_AMD64_LINUX` is enabled. It connects Linux-only address-space, CET/NOP, and fault tests to the regression harness.

## Risks
All tests are Linux AMD64-specific, so enabling this directory on incompatible hosts would cause compile or runtime failures. Expected stderr files must track kernel/libc wording and Valgrind diagnostics.

## Test/Build Signals
`make check` should build four binaries and compare their filtered outputs against expected files. Build failures usually indicate missing AMD64 flags or Linux-only constants.
