# Research: sources/nasm/test/bisect.sh

## Purpose
Shell helper for bisecting NASM regressions against a prepared test and golden file. It rebuilds NASM at each revision and delegates pass/fail evaluation to `performtest.pl`.

## Important APIs/Data Structures
The operational API is the shell command sequence `./autogen.sh`, `./configure`, `make`, `NASMDIR=$(pwd)`, `cd`, `./performtest.pl`. Inputs are the current NASM checkout, a copied `test` directory, a prepared golden file, and `performtest.pl`; outputs are process exit codes suitable for `git bisect run`.

## Control Flow
The script records the current NASM directory, changes into the copied test workspace, regenerates build files with `autogen.sh`, configures using the original source tree, builds NASM, and then runs `performtest.pl` against one named test. The final command's exit status becomes the bisect verdict.

## Dependencies
It depends on `/bin/sh`, the NASM autotools build path (`autogen.sh`, `configure`, `make`), a copied test directory outside the tree, and `performtest.pl` with a golden reference file.

## Integration Points
The integration point is external to assembly encoding: developers can hand this script to `git bisect run` to classify revisions using the same test harness that normal NASM tests use. It bridges version-control search, local builds, and a single regression fixture.

## Risks
Risks include stale copied tests, missing autotools dependencies, environment-specific configure results, and false bisect answers if the golden file or selected test does not isolate the regression.

## Test/Build Signals
A good signal is a deterministic zero/nonzero exit code from `performtest.pl` after a clean rebuild. Build failures, configure failures, or harness setup errors are also meaningful because they stop the bisect run before the selected regression can be evaluated.
