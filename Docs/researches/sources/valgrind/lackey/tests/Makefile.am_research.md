# Research: sources/valgrind/lackey/tests/Makefile.am

## Purpose
This Automake fragment wires Lackey's regression tests into Valgrind's shared tool-test infrastructure and distributes the local stderr filter plus expected test files.

## Important APIs/Data Structures
It includes `$(top_srcdir)/Makefile.tool-tests.am`, sets `dist_noinst_SCRIPTS = filter_stderr`, and declares `EXTRA_DIST = true.stderr.exp true.vgtest`.

## Control Flow
There is no runtime logic in the Makefile. Automake uses the included shared test rules and the listed files to package and run the Lackey test.

## Dependencies
It depends on Valgrind's top-level tool-test Automake support and on the local `filter_stderr` script. The expected files `true.stderr.exp` and `true.vgtest` are part of the test contract.

## Integration Points
This file integrates Lackey's tests with the Valgrind test suite. The filter script is distributed so the harness can normalize output differences before comparing expected stderr.

## Risks
Because only one script and two expected files are listed, missing or renamed tests would silently drop coverage. Any shared test-infrastructure variable changes in `Makefile.tool-tests.am` could affect this fragment.

## Test/Build Signals
Automake generation should include the Lackey test files in distribution. Running the Valgrind test suite should execute the `true.vgtest` case and use `filter_stderr` for comparison.
