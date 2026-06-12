# Research: sources/valgrind/tests/is_ppc64_BE.c

## Purpose
This probe exits successfully only when compiled for Valgrind's big-endian ppc64 Linux platform.

## Important APIs/Data Structures
The only API is `main`, guarded by `VGP_ppc64be_linux`.

## Control Flow
At runtime it returns 0 if `VGP_ppc64be_linux` was defined at compile time; otherwise it returns 1.

## Dependencies
Depends on the build injecting the correct Valgrind platform macro. Standard headers are included but not materially used.

## Integration Points
Used by test predicates that need to gate ppc64 big-endian-only cases.

## Risks
It reports the configured build target, not a dynamic runtime endian probe. Cross or multiarch scenarios must interpret it accordingly.

## Test/Build Signals
Compilation plus exit code under the target build is the validation signal.
