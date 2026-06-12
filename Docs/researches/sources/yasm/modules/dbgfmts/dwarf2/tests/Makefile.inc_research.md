# Research: sources/yasm/modules/dbgfmts/dwarf2/tests/Makefile.inc

## Purpose
This make fragment aggregates DWARF2 debug-format test groups for the automake-style test suite.

## Important APIs/data structures
It appends four nested make fragments to `EXTRA_DIST` and includes them: `gen64`, `pass32`, `pass64`, and `passwin64`.

## Control flow
When the parent DWARF2 `Makefile.inc` includes this file, the listed test group make fragments are distributed and then included, allowing each group to register its own `TESTS` entries and expected-output files.

## Dependencies
It depends on parent make variables and on all referenced nested `Makefile.inc` files existing. Only three of the four nested fragments are part of this listed source subset; `passwin64` is referenced but not researched here.

## Integration points
This file is the bridge from the DWARF2 module build metadata to its test suites. It ensures generated-output tests and pass-through tests are visible to the global test runner.

## Risks
If a nested include is missing from a release tarball, the test suite can fail during make parsing. If a group adds test data but forgets to update its nested fragment, this aggregate file will not see it.

## Test/build signals
The signal is make-test discovery: `make check` should include the DWARF2 gen64, pass32, pass64, and passwin64 groups after this fragment is included.
