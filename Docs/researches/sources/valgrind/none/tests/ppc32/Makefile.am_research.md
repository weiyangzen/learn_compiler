# Research: sources/valgrind/none/tests/ppc32/Makefile.am

## Purpose

`Makefile.am` defines the PowerPC 32-bit Valgrind none-tool test programs, expected-output distribution files, scripts, architecture-specific compiler flags, and math-library links.

## Important APIs and Data Structures

- `include $(top_srcdir)/Makefile.tool-tests.am` imports common Valgrind test harness rules.
- `dist_noinst_SCRIPTS = filter_stderr` packages the local stderr filter.
- `EXTRA_DIST` lists `.vgtest`, `.stdout.exp`, `.stderr.exp`, alternate expected files, and `opcodes.h`.
- `check_PROGRAMS` enumerates compiled ppc32 test executables, including `allexec`, `bug129390-ppc32`, `bug139050-ppc32`, and `data-cache-instructions`.
- Conditional variables derive feature flags from `HAS_ALTIVEC`, `HAS_VSX`, `HAS_DFP`, `HAS_ISA_2_07`, and `SUPPORTS_HTM`.

## Control Flow

Automake reads this file to generate make rules. The common test include provides harness behavior, `check_PROGRAMS` determines what gets built for `make check`, and conditional blocks add architecture feature flags. Per-program `*_CFLAGS` and `*_LDADD` then specialize compilation for AltiVec, VSX, DFP, ISA 2.07, HTM, and math tests.

## Dependencies

The file depends on configure substitutions such as `@FLAG_M32@` and `@FLAG_W_NO_NONNULL@`, Automake conditionals for CPU features, and compiler support for flags like `-maltivec`, `-mabi=altivec`, `-mvsx`, `-mhard-dfp`, `-mcpu=power6`, `-mcpu=power8`, `-mhtm`, and `-mregnames`.

## Integration Points

It is the build integration layer for `none/tests/ppc32`. It connects source files to Valgrind's test harness, ensures expected files are distributed, and chooses build options compatible with the instruction families each test exercises.

## Risks

Incorrect feature gating can build tests on unsupported hardware or skip coverage on capable systems. Compiler flag drift can cause tests to compile with incompatible ABIs. The explicit `-std=gnu99` for `test_dfp2` guards against C23 function-pointer diagnostics; removing it can break newer compilers.

## Test and Build Signals

`make check` in the ppc32 test directory should build every program listed in `check_PROGRAMS` that the configured platform supports. Build logs should show `@FLAG_M32@` and feature flags where applicable. Missing expected files, unsupported compiler options, or unresolved `-lm` users are direct signals of integration problems.
