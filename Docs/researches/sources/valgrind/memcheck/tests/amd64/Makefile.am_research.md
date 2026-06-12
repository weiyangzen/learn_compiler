# Research: sources/valgrind/memcheck/tests/amd64/Makefile.am

## Purpose
This Automake file defines shared amd64 Memcheck instruction and regression tests, independent of a specific OS except where explicitly gated.

## Important APIs/Data Structures
It defines `INSN_TESTS`, `EXTRA_DIST`, `check_PROGRAMS`, and target-specific build flags. Conditional gates include `BUILD_AVX_TESTS`, `HAVE_ASM_CONSTRAINT_P`, `COMPILER_IS_CLANG`, and `VGCONF_OS_IS_DARWIN`.

## Control Flow
Automake registers filters and expected output, builds the default amd64 test set, conditionally adds AVX tests and special instruction tests, and applies 64-bit flags. Some binaries use no-PIE linking, x87-specific compiler options, or C++ source overrides.

## Dependencies
It includes `Makefile.tool-tests.am` and relies on configure substitutions such as `@FLAG_M64@` and `@LDFLAG_NO_PIE@`. The listed tests depend on inline assembly, SSE/AVX assembler support, and expected output/filter files.

## Integration Points
The top-level Memcheck tests enter this directory when amd64 architecture tests are enabled. It ties instruction-level VEX/Memcheck regressions to the Valgrind test harness.

## Risks
Instruction tests are sensitive to compiler, assembler, OS, PIE defaults, and CPU feature availability. The Makefile's conditionals prevent known-bad combinations such as AVX tests without AVX support.

## Test/Build Signals
Successful `make check` builds the selected amd64 programs and matches stdout/stderr expectations. Conditional omission of some tests is expected on unsupported compilers or platforms.
