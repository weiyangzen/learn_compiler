# Research: sources/valgrind/memcheck/tests/riscv64-linux/Makefile.am

## Purpose

`riscv64-linux/Makefile.am` registers riscv64 Linux Memcheck tests with the automake harness. It covers context preservation for integer and floating state plus scalar Memcheck behavior.

## Important APIs and Data Structures

Important automake variables are `dist_noinst_SCRIPTS`, `EXTRA_DIST`, `check_PROGRAMS`, `AM_CFLAGS`, `AM_CXXFLAGS`, and `AM_CCASFLAGS`. Test programs listed are `context_float`, `context_integer`, and `scalar`.

## Control Flow

Automake includes the shared tool-test makefile, distributes the expected stdout/stderr and `.vgtest` files, builds the three check programs, and appends `@FLAG_M64@` to C, C++, and assembler flags.

## Dependencies

It depends on top-level Valgrind automake infrastructure, a local `filter_stderr` script named in `dist_noinst_SCRIPTS`, riscv64-capable compiler/assembler tools, and the adjacent test sources/expectation files.

## Integration Points

This makefile is the riscv64 Linux subdirectory's hook into `make check`, ensuring architecture-specific Memcheck tests build with 64-bit flags and are packaged with their expected outputs.

## Risks

If `@FLAG_M64@` is wrong or omitted, tests may compile for the wrong ABI. Missing distribution entries can make out-of-tree or release-tarball test runs fail even if in-tree builds pass.

## Test and Build Signals

Signals are successful `make check` builds for the three listed programs and expected output matches for `context_float`, `context_integer`, and `scalar` on riscv64 Linux.
