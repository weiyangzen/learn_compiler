# Research: sources/valgrind/exp-bbv/tests/ppc32-linux/Makefile.am

## Purpose
Automake manifest for PPC32 Linux exp-bbv tests.

## Important APIs/Data Structures
Defines `dist_noinst_SCRIPTS = filter_stderr`, `check_PROGRAMS = million ll`, expected files in `EXTRA_DIST`, per-target `_SOURCES`, assembler flags, and linker flags.

## Control Flow
Automake includes the shared `Makefile.tool-tests.am`, builds the two assembly programs during `make check`, distributes expected stderr/stdout/post/vgtest artifacts, and uses architecture-specific compile/link options.

## Dependencies
Depends on Valgrind's top-level test make rules, GNU automake variables, 32-bit PPC assembler support, `logo.include` through `-Xassembler -I$(top_srcdir)/exp-bbv/tests`, and static freestanding linking.

## Integration Points
Connects `ll.S`, `million.S`, `filter_stderr`, and their expected outputs to the Valgrind regression suite.

## Risks
`-m32`, `-nostartfiles`, and `-nodefaultlibs` must match the platform toolchain. If expected files are omitted from `EXTRA_DIST`, distcheck or out-of-tree test runs can fail.

## Test/Build Signals
Healthy signals are successful assembly/link of `million` and `ll`, distribution of listed expectation files, and passing `.vgtest` comparisons.
