# Research: sources/valgrind/perf/Makefile.am

## Purpose
This automake fragment defines the Valgrind performance test suite programs, scripts, data files, and per-target compiler/linker flags. It connects the C benchmark sources and `.vgperf` descriptors to the common tool-test build framework.

## Important APIs/Data Structures
`include $(top_srcdir)/Makefile.tool-tests.am` imports shared Valgrind test build rules. `dist_noinst_SCRIPTS = vg_perf` installs the performance runner script into the distribution but not as an installed program.

`EXTRA_DIST` lists the `.vgperf` descriptors and `test_input_for_tinycc.c` that must be shipped even though they are not compiled directly by automake. `check_PROGRAMS` declares the benchmark executables: `bigcode`, `bz2`, `fbench`, `ffbench`, `heap`, `many-loss-records`, `many-xpts`, `memrw`, `sarp`, and `tinycc`.

Global `AM_CFLAGS` and `AM_CXXFLAGS` append `-O` and `$(AM_FLAG_M3264_PRI)`. Per-target overrides add warning suppressions or stronger optimization: `bz2_CFLAGS`, `fbench_CFLAGS`, `ffbench_CFLAGS`, `tinycc_CFLAGS`, plus `ffbench_LDADD = -lm` and `memrw_LDADD = -lpthread`.

## Control Flow
There is no runtime control flow. At build-generation time, automake reads this file, expands the inherited common rules, includes the distribution-only performance descriptors, and generates build rules for each `check_PROGRAMS` target. During `make check` or performance-test execution, the generated rules compile the benchmarks with the listed flags and make the `.vgperf` descriptors available to `vg_perf`.

## Dependencies
The file depends on the top-level Valgrind automake infrastructure, especially `Makefile.tool-tests.am`, `AM_FLAG_M3264_PRI`, and configure-time warning flag substitutions such as `@FLAG_W_NO_UNUSED_BUT_SET_VARIABLE@` and `@FLAG_W_NO_POINTER_SIGN@`. It also depends on system math and pthread libraries for `ffbench` and `memrw`.

## Integration Points
This is the integration point for all sources in `sources/valgrind/perf` that are listed as check programs, including `bigcode.c` and `bz2.c`. The `.vgperf` files define how those binaries are run under Valgrind performance measurement, while this Makefile ensures the binaries and descriptors are available in source and build trees.

## Risks
Changing global optimization or architecture flags affects every benchmark and can invalidate historical performance comparisons. Removing items from `EXTRA_DIST` can break out-of-tree or distribution performance runs even if local compilation still works. Per-target warning suppressions are part of keeping imported benchmark code buildable; tightening them may expose noisy third-party or generated-style code.

## Test/Build Signals
The main build signal is successful automake-generated compilation of all `check_PROGRAMS`. Runtime performance signals come from `vg_perf` consuming the `.vgperf` descriptors. Link failures for `ffbench` or `memrw` point to missing `-lm` or `-lpthread` handling, and missing descriptor files indicate `EXTRA_DIST` drift.
