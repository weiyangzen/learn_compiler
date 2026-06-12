# Research: sources/valgrind/none/tests/amd64/filter_stderr

## Purpose

This shell script delegates amd64-local stderr filtering to the parent directory's shared `filter_stderr` script. It gives tests in this directory a local filter entry point without duplicating filter logic.

## Important APIs/Data Structures

- Shebang: `#! /bin/sh`.
- Single command: `../filter_stderr`.
- No variables, functions, or explicit exit handling are defined.

## Control Flow

The script starts a POSIX shell and invokes `../filter_stderr`. Standard input, stdout, stderr, and exit status follow the delegated script under normal shell behavior.

## Dependencies

- Requires `/bin/sh`.
- Depends on `../filter_stderr` being present and executable relative to the current working directory used by the test runner.
- Unlike `filter_cpuid`, this script does not resolve its own directory via `$0`.

## Integration Points

- Serves as the local stderr filter for amd64 tests.
- It is also called by `filter_cpuid` in this same listed group.
- Reuses shared normalization behavior from the parent test directory.

## Risks

- Relative path resolution depends on the process working directory; running the script from an unexpected directory can fail.
- There is no fallback or diagnostic wrapper around the delegated script.
- Any behavior change in the parent filter affects all amd64 tests using this wrapper.

## Test/Build Signals

- Build signal: no compilation; executable bit and shell syntax are the relevant checks.
- Runtime signal: output should match the parent `../filter_stderr` behavior exactly.
- Failure signal: `../filter_stderr: not found` or permission errors indicate runner working-directory or file-mode problems.
