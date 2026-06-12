# Research: sources/valgrind/none/tests/nanomips/Makefile.am

## Purpose

`Makefile.am` defines the Automake integration for the nanoMIPS none-test directory. It lists scripts, expected-output fixtures, check programs, and per-program source/assembler flags.

## Important APIs/Data Structures

- `include $(top_srcdir)/Makefile.tool-tests.am` imports the shared Valgrind test build rules.
- `dist_noinst_SCRIPTS = filter_stderr` installs the local stderr filter as a distributed non-installed script.
- `EXTRA_DIST` lists `.vgtest` and `.stdout.exp` files for arithmetic, bits, branches, load/store, move, and PC-instruction tests.
- `check_PROGRAMS` declares `arithmetic`, `bits`, `branches`, `load_store`, `move`, `pc_instructions`, and `allexec`.
- Per-target `_CCASFLAGS` add `-Wa,-mpic` for assembly-heavy programs.
- Per-target `_SOURCES` associate assembly tests with `mwrap_printf.c` or C tests with their source files.

## Control Flow

Automake consumes this declarative file during build-system generation. During `make check`, the listed `check_PROGRAMS` are built, the shared test rules discover the `.vgtest` files listed in `EXTRA_DIST`, and `filter_stderr` is available for tests that need stderr normalization.

## Dependencies

- Depends on the top-level Valgrind Automake test infrastructure included through `Makefile.tool-tests.am`.
- Assembly targets depend on nanoMIPS assembler support and `-Wa,-mpic`.
- Several assembly programs depend on `mwrap_printf.c` as their printf wrapper.
- Expected-output and `.vgtest` files named in `EXTRA_DIST` are part of the test contract.

## Integration Points

- This file is the main build-harness entry point for the nanoMIPS tests in this directory.
- It wires source files to executable names that the `.vgtest` files reference.
- It ensures `filter_stderr` and expected-output fixtures are distributed with the test suite.

## Risks

- Omitting a source from `_SOURCES` or a fixture from `EXTRA_DIST` can produce build or distribution-only failures.
- The `-Wa,-mpic` assembler flag is target-specific; unsupported assemblers will fail early.
- `allexec` appears in `check_PROGRAMS` but has no local `_SOURCES` assignment here, so it relies on Automake defaults or shared rules.
- Adding a new nanoMIPS test requires coordinated updates to program lists, fixtures, and possibly filters.

## Test/Build Signals

- Build signal: `make check` in this area builds every `check_PROGRAMS` target.
- Distribution signal: `make distcheck` includes the files listed in `EXTRA_DIST` and `dist_noinst_SCRIPTS`.
- Runtime validation signal: `.vgtest` files compare program stdout against the corresponding `.stdout.exp` fixtures.
