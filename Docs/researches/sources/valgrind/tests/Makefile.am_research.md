# Research: sources/valgrind/tests/Makefile.am

## Purpose
This Automake test fragment declares shared Valgrind regression-test helpers, feature-probe programs, portable headers, and conditional compiler flags used by the test harness.

## Important APIs/Data Structures
Important variables include `ISA_2_05_FLAG`, `ISA_2_06_FLAG`, `ISA_2_07_FLAG`, `min_power_isa_FLAGS`, `dist_noinst_SCRIPTS`, `noinst_SCRIPTS`, `noinst_HEADERS`, `check_PROGRAMS`, `AM_CFLAGS`, `AM_CXXFLAGS`, `x86_amd64_features_CFLAGS`, and `min_power_isa_CFLAGS`.

## Control Flow
Automake includes `Makefile.tool-tests.am`, computes ISA flags from configure conditionals, lists scripts/headers/programs to distribute or build for checks, applies 32/64-bit priority flags, and gives Darwin x86 feature tests `-mdynamic-no-pic`.

## Dependencies
Depends on configure-time conditionals such as `HAS_ISA_2_05` and `VGCONF_OS_IS_DARWIN`, plus top-level Automake definitions such as `AM_FLAG_M3264_PRI`.

## Integration Points
Integrates the C probe programs and shell/perl filters in `tests/` with `make check` and Valgrind's regression framework. It also feeds `check_makefile_consistency`, which verifies filter/script distribution declarations.

## Risks
Omitting a helper from the right distribution variable can break release tarballs or post-regression checks. Conditional ISA support may be incomplete because only the listed ISA flags are wired here while the C probe contains newer macro checks too.

## Test/Build Signals
`make check`, `make distcheck`, and `tests/post_regtest_checks` are the main validation signals. Compilation of all `check_PROGRAMS` validates the configured platform macros.
