# Research: sources/valgrind/dhat/tests/Makefile.am

## Purpose

This Automake fragment declares the DHAT regression test programs, expected output files, filter scripts, and per-test compiler flags. It integrates DHAT's tests with Valgrind's shared tool-test harness.

## Important APIs/data structures

- `include $(top_srcdir)/Makefile.tool-tests.am` imports the common Valgrind test build rules.
- `dist_noinst_SCRIPTS` distributes filter scripts without installing them.
- `EXTRA_DIST` lists `.stderr.exp` and `.vgtest` files that must ship with the source distribution.
- `check_PROGRAMS` lists compiled test executables: `acc`, `ad-hoc`, `basic`, `big`, `copy`, `empty`, `sig`, `single`, and `user_histo1`.
- Per-target variables customize warnings and language standard.

## Control flow

Automake reads this file during configuration/makefile generation. The common tool-test rules build each `check_PROGRAMS` target for regression execution and package the declared expected/test descriptor files. `copy_CFLAGS` disables builtin copy expansion so the replacement functions are exercised. `user_histo1` is explicitly compiled from C++ source with C++11 enabled.

## Dependencies

The file depends on Valgrind's top-level test harness makefile and platform flag variables such as `AM_FLAG_M3264_PRI`. It also depends on expected files and `.vgtest` descriptors not shown in this subset.

## Integration points

The filter scripts declared here are referenced by `.vgtest` descriptors. The C/C++ test sources compile into executables used by `perl tests/vg_regtest dhat`. The DHAT viewer tests in `dh_test.js` mirror outputs generated from several of these programs, but are not driven by this Automake file.

## Risks

Missing entries in `EXTRA_DIST` can break source distribution testing even when local builds pass. Removing `-fno-builtin` from `copy_CFLAGS` can let the compiler inline or optimize away the calls DHAT copy mode is meant to intercept. Warning suppressions are intentional for tests that ignore results or use intentionally simple allocation patterns.

## Test/build signals

`make check` or `perl tests/vg_regtest dhat` should build all listed programs and run their `.vgtest` descriptors. Distribution checks should include all `EXTRA_DIST` files and scripts. A failure isolated to `copy` can indicate compiler builtins bypassing DHAT's replacement layer.
