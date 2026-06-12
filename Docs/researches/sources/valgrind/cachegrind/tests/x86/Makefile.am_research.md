# Research: sources/valgrind/cachegrind/tests/x86/Makefile.am

## Purpose
This Automake file defines x86-specific Cachegrind tests. It builds the assembly program that exercises unusual x87 memory operations and distributes its test metadata.

## Important APIs/Data Structures
Key variables are `dist_noinst_SCRIPTS`, `EXTRA_DIST`, `check_PROGRAMS`, `AM_CFLAGS`, `AM_CXXFLAGS`, `AM_CCASFLAGS`, `fpu_28_108_SOURCES`, and `fpu_28_108_LDFLAGS`.

## Control Flow
Automake includes shared tool-test rules, distributes `filter_stderr` and the `.vgtest`/`.exp` files, builds `fpu-28-108` from `fpu-28-108.S`, and applies 32-bit/MMX/SSE assembler/compiler flags.

## Dependencies
It depends on architecture configuration enabling x86 tests, `tests/asm.h`, and `@LDFLAG_NO_PIE@` to avoid linker warnings.

## Integration Points
The parent Cachegrind tests makefile conditionally enters this subdirectory when x86 is included.

## Risks
The assembly is intended for 32-bit x86-style x87 instructions, so flags and architecture guards are important. PIE defaults can cause noisy or failing links.

## Test/Build Signals
Passing `make check` for the x86 subdirectory should assemble and run `fpu-28-108` under Cachegrind.
