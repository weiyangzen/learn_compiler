# Research: sources/meson/run_cross_test.py

## Purpose
This script is a compatibility wrapper for running Meson's project tests through a cross compiler. It forwards to `run_project_tests.py` with cross-file arguments and optional metadata from JSON wrapper files.

## Important APIs/Data Structures
`runtests(cross_file, failfast, cross_only, test_list, env=None)` builds and executes the `run_project_tests.py` command. `main()` parses `--failfast`, `--cross-only`, and a positional `cross_file`. JSON cross descriptors are expected to contain `file`, `env`, and `tests` keys.

## Control Flow
`main()` parses arguments, tries to read the cross file as JSON, resolves the real cross file relative to the descriptor, merges descriptor environment values into a copy of `os.environ`, and calls `runtests()` with the descriptor test list. If any exception occurs during JSON handling, it treats the argument as a normal cross file and runs the `common` test set. `runtests()` optionally adds native tests, failfast, cross-file, and native-file arguments before calling the project test runner.

## Dependencies
Dependencies include `argparse`, `subprocess`, `pathlib.Path`, `json`, `os`, `mesonbuild.mesonlib.python_command`, and `mesonbuild.coredata.version`.

## Integration Points
The script integrates with `run_project_tests.py`, Meson's cross-file test data, and CI jobs that need cross-only or mixed native/cross project tests. The `cross/none.txt` native file is used to suppress native compiler use for cross-only runs.

## Risks
The broad `except Exception` fallback can hide malformed JSON descriptors and silently run only common tests. It assumes `run_project_tests.py` is available in the current working directory. Environment values from JSON override process environment for the child test run.

## Test/Build Signals
Signals are the exit code from `run_project_tests.py`, printed version banner, and successful execution of requested cross test categories under Ninja. Cross-only mode should avoid native tests and use `cross/none.txt`.
