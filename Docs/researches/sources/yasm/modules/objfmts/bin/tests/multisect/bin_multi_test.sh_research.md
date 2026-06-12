# Research: sources/yasm/modules/objfmts/bin/tests/multisect/bin_multi_test.sh

## Purpose
Provides the regression driver for every multisect raw-binary fixture in the directory.

## Important APIs/Data Structures
Uses shell variables for counters and generated file names, sets `YASM_TEST_SUITE=1`, calls `./yasm -f bin --mapfile=...`, calls `./test_hd`, and compares with `diff -w`.

## Control Flow
Creates `results`, loops over `${srcdir}/modules/objfmts/bin/tests/multisect/*.asm`, derives base names, runs Yasm through stdin, then classifies crashes, unexpected errors, missing expected errors, object mismatches, warning mismatches, and map mismatches.

## Dependencies
Depends on `srcdir`, `./yasm`, `./test_hd`, POSIX shell tools, and golden `.hex`, `.map`, and optional `.errwarn` files.

## Integration Points
Registered by `Makefile.inc` as the single Automake test for this group.

## Risks
The script treats filenames containing `err` as negative tests, so naming conventions are part of behavior. It also assumes all `.asm` files in the directory are test cases.

## Test/Build Signals
Outputs a compact status line such as dots and failure letters, then exits with the failure count.
