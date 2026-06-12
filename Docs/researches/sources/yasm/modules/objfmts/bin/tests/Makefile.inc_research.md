# Research: sources/yasm/modules/objfmts/bin/tests/Makefile.inc

## Purpose
This Automake include registers the flat binary object-format test script and packages its fixtures and expected outputs.

## Important APIs/Data Structures
It appends `bin_test.sh` to `TESTS` and lists numerous `.asm`, `.hex`, and `.errwarn` files in `EXTRA_DIST`, including integer, float, ORG, absolute, RIP-relative, reserve, shift, and multisect test artifacts.

## Control Flow
The parent bin makefile includes this file, adding the script to automated tests and then including the multisect tests fragment.

## Dependencies
It depends on the shared `out_test.sh` harness, the listed fixture files, expected outputs, and the nested `multisect/Makefile.inc`.

## Integration Points
This is the test-suite bridge for `bin-objfmt.c`. The listed files are assembled by `bin_test.sh` with `-f bin`.

## Risks
Tests listed in `EXTRA_DIST` but not matched by the shared harness's naming expectations can be packaged but not actually checked. Missing expected warning files can hide intended diagnostic coverage.

## Test/Build Signals
`make check` should run `modules/objfmts/bin/tests/bin_test.sh`, and distribution builds should include every listed fixture and expected output.
