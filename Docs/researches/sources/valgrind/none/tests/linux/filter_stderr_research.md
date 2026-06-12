# Research: sources/valgrind/none/tests/linux/filter_stderr

## Purpose
This shell wrapper delegates stderr filtering for Linux tests to the parent directory's `filter_stderr` script. It exists so Linux-specific test files can reference a local filter name while reusing the shared implementation.

## Important APIs/data structures
The file uses the POSIX shell interpreter declared by `#! /bin/sh`. Its only command is `../filter_stderr`; there are no shell variables, arguments, or local data structures.

## Control flow
Execution enters the shell script and immediately invokes the sibling filter one directory above the Linux test directory. Exit status is inherited from that command unless the shell reports an execution error.

## Dependencies
The wrapper depends on `/bin/sh` and on `../filter_stderr` existing and being executable in the test runtime's working directory. It does not define filtering logic itself.

## Integration points
The integration point is the Valgrind test harness's stderr normalization path. Linux tests can specify or call this local filter, which forwards to the common normalization script.

## Risks
The script is path-sensitive: it assumes the current working directory or script invocation context makes `../filter_stderr` correct. If executed from an unexpected directory, it can fail with command-not-found or permission errors.

## Test/build signals
There is no compilation step. Runtime success is transparent delegation to `../filter_stderr`; failure signals are shell execution errors or a nonzero status from the delegated filter.
