# Research: sources/valgrind/none/tests/scripts/Makefile.am

## Purpose
Defines automake metadata for the script-execution tests under `none/tests/scripts`, listing helper scripts and expected-output assets for distribution.

## Important APIs/Data Structures
Uses `dist_noinst_SCRIPTS` for filter scripts and `EXTRA_DIST` for shell-script test inputs, `.vgtest` descriptors, and platform-specific expected stderr/stdout files.

## Control Flow
Automake reads this file during build-system generation. It does not execute tests directly; it declares which script assets are available to the Valgrind test harness.

## Dependencies
Includes `$(top_srcdir)/Makefile.tool-tests.am` and relies on automake variables. The listed assets are sibling files in the scripts test directory.

## Integration Points
Integrates the script invocation tests into Valgrind's `make check`/distribution machinery.

## Risks
Omitting a script or expected file from `EXTRA_DIST` can break out-of-tree or distribution test runs. Platform-specific expected files make maintenance sensitive to shell diagnostics.

## Test/Build Signals
Build signal is successful automake processing and distributed test assets. Test signal comes from the `.vgtest` files that consume these scripts.
