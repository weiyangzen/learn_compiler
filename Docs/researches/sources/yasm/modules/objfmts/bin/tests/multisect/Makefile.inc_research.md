# Research: sources/yasm/modules/objfmts/bin/tests/multisect/Makefile.inc

## Purpose
Registers the binary object-format multisect regression harness with the Automake test suite and ensures the shell driver, assembly fixtures, expected hex dumps, maps, and expected diagnostics are shipped in distributions.

## Important APIs/Data Structures
Uses Automake variables `TESTS` and `EXTRA_DIST`. `TESTS` adds `modules/objfmts/bin/tests/multisect/bin_multi_test.sh`; `EXTRA_DIST` enumerates every input and golden sidecar.

## Control Flow
There is no runtime flow. During build-system evaluation, the file appends one test script and many distribution artifacts.

## Dependencies
Depends on top-level Automake inclusion and on the corresponding `.asm`, `.hex`, `.map`, and `.errwarn` files being present with stable names.

## Integration Points
Included by the bin object-format test build. It feeds `make check` by exposing the single harness that loops over the multisect assembly files.

## Risks
The list is manual, so adding or renaming a fixture without updating this file can silently omit it from release archives or test execution.

## Test/Build Signals
Success is visible when `make check` runs `bin_multi_test.sh` and source distributions contain all listed fixtures and golden outputs.
