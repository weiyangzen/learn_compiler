# Research: sources/valgrind/none/tests/arm64/filter_stderr

## Purpose
This ARM64-local shell wrapper delegates stderr normalization to the parent directory's shared `filter_stderr` script. It lets ARM64 test definitions reference a local filter path while reusing common Valgrind stderr filtering behavior.

## Important APIs/Data Structures
- The script has a POSIX shell shebang: `#! /bin/sh`.
- Its only command is `../filter_stderr`.
- It has no local variables, arguments handling, or custom filtering rules.

## Control Flow
When executed, the shell invokes `../filter_stderr` and lets that script process the inherited stdin, stdout, stderr, arguments, and exit status according to normal shell command behavior.

## Dependencies
- POSIX `/bin/sh`.
- A valid executable or shell script at `sources/valgrind/none/tests/filter_stderr` relative to this script's directory at runtime.
- The surrounding harness must invoke the script from a working directory where `../filter_stderr` resolves as intended, or use a shell setup that preserves that relative path assumption.

## Integration Points
The file is an ARM64 test-suite integration shim. It provides architecture-directory-local naming while centralizing actual stderr filtering in the shared `none/tests` helper.

## Risks
- Relative path resolution is sensitive to the current working directory because the script does not compute its own directory.
- Any behavior change in the parent `filter_stderr` immediately affects ARM64 tests using this wrapper.
- The wrapper does not use `exec`, so process metadata differs slightly from directly running the parent script, though the exit status should normally propagate.

## Test/Build Signals
There is no build step. Runtime success is successful delegation to `../filter_stderr` with the same filtered output and exit status expected from the shared helper.
