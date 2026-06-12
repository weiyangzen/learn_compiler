# Research: sources/valgrind/none/tests/mips64/Makefile.am

## Purpose
This Automake file registers the Valgrind none-tool MIPS64 test programs, expected outputs, vgtest descriptors, architecture flags, and per-test compiler options. It is the build-system integration layer for the MIPS64 sources in this directory.

## Important APIs/Data Structures
- `include $(top_srcdir)/Makefile.tool-tests.am` imports the shared Valgrind test build rules.
- `dist_noinst_SCRIPTS = filter_stderr` ships the stderr-filter helper without installing it.
- `EXTRA_DIST` lists expected stdout variants, `.vgtest` descriptors, helper headers, and noncompiled test assets that must be included in distributions.
- `check_PROGRAMS` lists executable tests built for `make check`.
- `AM_CFLAGS`, `AM_CXXFLAGS`, and `AM_CCASFLAGS` append `@FLAG_M64@` so C, C++, and assembly compilation target 64-bit MIPS.
- Per-program variables such as `cvm_bbit_CFLAGS`, `fpu_arithmetic_CFLAGS`, and `msa_*_CFLAGS` add feature flags, debug/no-optimization flags, or `-lm`.
- `test_math_SOURCES = test_math.cpp` declares the C++ source for the math test.

## Control Flow
Automake reads this file to build distribution and test targets. During configuration, substitutions such as `@FLAG_M64@`, `@FLAG_OCTEON@`, `@FLAG_OCTEON2@`, and `@FLAG_MSA@` are resolved. `make check` then builds every `check_PROGRAMS` entry with global and per-test flags and runs tests through their `.vgtest` descriptors and expected output files.

## Dependencies
The file depends on the repository's top-level Automake infrastructure, Valgrind test harness conventions, and configure-time detection of MIPS64, Octeon, MSA, and warning flags. It also depends on every listed source, expected-output, descriptor, and helper header being present under `sources/valgrind/none/tests/mips64`.

## Integration Points
This is the central registration point for many files in this work item: `MIPS64r6int`, `allexec`, `arithmetic_instruction`, `branch_and_jump_instructions`, `branch_pc`, and `branches` are listed in `check_PROGRAMS`, and their expected outputs or `.vgtest` files are included in `EXTRA_DIST`. It also controls whether C++ tests receive the right source classification and whether architecture-specific tests are compiled with the required feature flags.

## Risks
Missing an expected-output variant from `EXTRA_DIST` can break packaged test runs even if in-tree tests pass. Incorrect global `@FLAG_M64@` propagation would build tests for the wrong ABI. Feature-specific CFLAGS are necessary for Octeon/MSA tests; applying them too broadly or too narrowly can cause assembler failures or vacuous coverage.

## Test/Build Signals
Healthy build-system behavior is visible through `make check` compiling every `check_PROGRAMS` entry and the distribution target containing all `.vgtest`, `.stdout.exp*`, and helper files. Failures include Automake complaints about unknown programs, missing distributed files, linker errors from absent `-lm`, or assembler errors from missing architecture flags.
