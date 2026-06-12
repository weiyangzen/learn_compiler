# Research: sources/yasm/tools/python-yasm/tests/python_test.sh

## Purpose
This shell script is the executable test harness for the Python bindings. It can run a minimal static sanity check or execute selected unittest classes through the `tests` package.

## Important APIs/Data Structures
- `srcdir` defaults to `.` and locates source tests.
- `PYTHON` defaults to `python` and selects the interpreter.
- `--sanity` runs a grep-based static check for `except None:`.
- Normal execution injects `tools/python-yasm` and `build/lib.*` into `sys.path` before importing `tests`.

## Control Flow
The script enables `set -e`, handles help and sanity modes, then launches a Python one-liner. The one-liner finds the built extension directory with `glob.glob('build/lib.*')[0]` and exits with the boolean result from `tests.unit()`.

## Dependencies
It depends on POSIX shell utilities, `grep`, a configured Python interpreter, the source test directory, and a completed extension build under `build/lib.*`.

## Integration Points
`tests/Makefile.inc` registers this script as the automake test when Python bindings are enabled. It is also the path that maps optional command-line suite names to `tests.unit()`.

## Risks
`glob.glob('build/lib.*')[0]` fails with `IndexError` if the extension has not been built. The Python one-liner is Python 2-oriented because the imported tests use Python 2 syntax. The sanity grep returns nonzero when no match is found, which under `set -e` can make a clean tree look like a failed sanity run depending on intended semantics.

## Test/Build Signals
A passing normal run exits 0 after printing compact unittest progress. `--help` should print usage and exit 0; `--sanity` should be interpreted carefully because grep's exit status is the signal.
