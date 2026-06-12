# Research: sources/yasm/modules/objfmts/bin/tests/bin_test.sh

## Purpose
This shell script drives the flat binary object-format regression tests.

## Important APIs/Data Structures
It invokes `${srcdir}/out_test.sh` with test name `bin_test`, fixture directory `modules/objfmts/bin/tests`, description `bin objfmt`, assembler option `-f bin`, and an empty output suffix.

## Control Flow
The script calls the shared harness and exits with its status.

## Dependencies
It depends on `srcdir`, the shared `out_test.sh`, the binary object-format module, and expected fixture outputs in the same directory.

## Integration Points
It is registered by `tests/Makefile.inc` and provides the common execution point for all listed bin fixtures.

## Risks
The empty suffix is significant for raw binary output; changing it could make the shared harness look for the wrong artifacts.

## Test/Build Signals
Success is a zero exit status from `out_test.sh` after all bin fixtures match expected bytes and diagnostics.
