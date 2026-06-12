# Research: sources/valgrind/tests/python_test.sh

## Purpose
This shell helper checks whether a usable Python 3 interpreter is available for tests that require Python.

## Important APIs/Data Structures
It exposes no functions; it uses `type python3` and a Python one-liner checking `sys.version_info >= (3,9)`.

## Control Flow
It exits 1 if `python3` is missing or too old, and 0 otherwise.

## Dependencies
Depends on POSIX shell and a `python3` executable in `PATH`.

## Integration Points
Used by regression tests or build steps that require Python 3.9 or newer.

## Risks
It does not report the discovered version, so failures require rerunning commands manually. Alternative interpreter names are not considered.

## Test/Build Signals
Exit status is the sole signal: 0 usable Python, 1 unavailable/too old.
