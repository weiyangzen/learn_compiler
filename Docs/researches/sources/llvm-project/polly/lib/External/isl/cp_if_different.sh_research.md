# Research: sources/llvm-project/polly/lib/External/isl/cp_if_different.sh

## Purpose
This script copies a source file to a destination only when the destination is missing or has different contents.

## Important APIs/data structures
It uses shell variables `SRC` and `DST`, `cmp -s`, and `cp`.

## Control flow
The script reads the first two command-line arguments, silently compares them, does nothing if they match, and otherwise copies `SRC` to `DST`.

## Dependencies
It depends on POSIX-like shell utilities `cmp` and `cp`.

## Integration points
Generated-file workflows use this pattern to avoid touching timestamps when file contents are unchanged.

## Risks
The shebang is written `#/bin/sh` instead of `#!/bin/sh`, so direct execution may fail unless invoked explicitly by a shell. The script does not validate argument count or copy errors beyond the command exit status.

## Test/build signals
A simple test should verify unchanged destination timestamp/content preservation and changed-source replacement. Build systems should invoke it with `sh` or fix the shebang.
