# Research: sources/yasm/tools/python-yasm/tests/Makefile.inc

## Purpose
This automake include registers the Python binding test files for distribution and conditionally adds the Python test runner to the test suite.

## Important APIs/Data Structures
- `EXTRA_DIST` lists `python_test.sh`, package initialization, and unit test modules.
- `TESTS_ENVIRONMENT += PYTHON=${PYTHON}` forwards the configured interpreter.
- `TESTS += tools/python-yasm/tests/python_test.sh` enables the shell harness only under `HAVE_PYTHON_BINDINGS`.

## Control Flow
During automake processing, the files are always included in release archives. At test time, the shell test is added only when Python bindings were configured and built.

## Dependencies
It depends on the top-level build defining `HAVE_PYTHON_BINDINGS` and `PYTHON`. It also assumes the extension build has produced a `build/lib.*` directory for the shell harness.

## Integration Points
This file connects the Python binding tests to the repository's broader automake `TESTS` mechanism and distribution packaging.

## Risks
If `HAVE_PYTHON_BINDINGS` is unset because Cython or Python support is missing, these tests silently do not run. The test path is hard-coded to `tools/python-yasm/tests/python_test.sh`, so directory layout changes require build-system updates.

## Test/Build Signals
The primary build signal is that `make check` includes `python_test.sh` when bindings are enabled. Distribution checks should also verify all listed Python tests are present in generated tarballs.
