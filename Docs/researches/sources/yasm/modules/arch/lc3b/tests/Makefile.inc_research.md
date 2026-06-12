# Research: sources/yasm/modules/arch/lc3b/tests/Makefile.inc

## Purpose
Automake test registration for LC-3b architecture fixtures.

## Important APIs/Data Structures
Adds `modules/arch/lc3b/tests/lc3b_test.sh` to `TESTS` and distributes LC-3b asm, expected `.hex`, and expected `.errwarn` files.

## Control Flow
Automake includes this fragment from the LC-3b module makefile so the test script and fixtures are packaged and run.

## Dependencies
Depends on the LC-3b test script and listed fixture/expected-output files.

## Integration Points
Integrates LC-3b architecture validation into the project test suite.

## Risks
Risk is adding a fixture without updating `EXTRA_DIST`, which would pass locally but fail from release tarballs.

## Test/Build Signals
Test signal is the LC-3b test script running as part of `make check`.
