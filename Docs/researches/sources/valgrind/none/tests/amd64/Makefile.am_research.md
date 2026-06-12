# Research: sources/valgrind/none/tests/amd64/Makefile.am

## Purpose
Defines the generic amd64 Nulgrind regression tests. It builds a large set of instruction semantics, decoder, CPU feature, and bug-regression programs, with conditional inclusion based on configured compiler and CPU instruction support.

## Important APIs/Data Structures
Key Automake variables include `dist_noinst_SCRIPTS`, `noinst_HEADERS`, `CLEANFILES`, `INSN_TESTS`, `EXTRA_DIST`, `check_PROGRAMS`, per-test `*_CFLAGS`, `*_LDFLAGS`, `*_LDADD`, `*_SOURCES`, and the `.def.c` generation rule. Feature conditionals include `BUILD_SSE3_TESTS`, `BUILD_SSSE3_TESTS`, `BUILD_PCLMULQDQ_TESTS`, `BUILD_ADDR32_TESTS`, `BUILD_AVX_TESTS`, `BUILD_AVX2_TESTS`, `BUILD_SSE42_TESTS`, `BUILD_TSX_TESTS`, and many others.

## Control Flow
The makefile first defines generated instruction tests and distribution artifacts. It builds a base amd64 program set, then conditionally appends tests for address-size override, ADX, AVX, FMA, AVX2, SSSE3, LZCNT, MOVBE, SSE4.2/AES, TSX, BMI, MPX, F16C, RDRAND, and RDSEED. Non-Darwin builds add extra tests that are not yet portable to Darwin. The `.def.c` rule uses `gen_insn_test.pl` to generate C files from instruction definitions.

## Dependencies
Depends on `Makefile.tool-tests.am`, Perl, the generator `gen_insn_test.pl`, architecture feature detection from configure, math library `-lm`, no-PIE linker flags for selected assembly-sensitive tests, and compiler-specific flags such as `-mfma`.

## Integration Points
Selected by the parent `none/tests/Makefile.am` when amd64 support is configured. It owns tests such as `aes`, `allexec`, `amd64locked`, and `asorep`, plus many generated instruction tests.

## Risks
This makefile is highly conditional, so missing configure detections can silently skip coverage. Generated `.def.c` sources add a generator dependency. Several tests depend on non-PIE code layout or CPU feature flags, and some are explicitly disabled on Darwin.

## Test/Build Signals
Build success includes generated C files from `.def`, amd64 test binaries, and feature-dependent binaries. Regression success is determined by matching the listed `.stdout.exp`, `.stderr.exp`, and `.vgtest` artifacts.
