# Research: sources/rust-bindgen/csmith-fuzzing/predicate.py

## Purpose
This predicate checks whether bindgen can process an input header, compile the emitted Rust bindings, and run generated layout tests. It also supports inverted expectations for testcase reduction.

## Important APIs/data structures
CLI groups include bindgen arguments, temp-file retention, input path, and reduction flags such as `--expect-bindgen-fail`, `--bindings-grep`, `--expect-compile-fail`, and `--expect-layout-tests-fail`. Helpers include `run_bindgen`, `run_rustc`, `run_layout_tests`, `regexp`, and `exit_1`.

## Control flow
`main` creates temp files, runs bindgen, optionally runs rustc, optionally runs layout tests, records exit status 1 for expected predicate failure and 2 for unexpected exceptions, then cleans temporary files unless requested otherwise.

## Dependencies
It depends on Python 3, Cargo, rustc, the parent bindgen `Cargo.toml`, subprocess execution, regex matching, and temporary files.

## Integration points
`driver.py` calls this script for every generated testcase and writes creduce predicates around its flags. It is the core pass/fail oracle for fuzzing and reduction.

## Risks
Regex matching is line-based and wraps patterns unless explicitly anchored. Appending an extra compile file mutates the temporary bindings before rustc runs. A successful command can be considered failure when an `--expect-*` mode is active.

## Test/build signals
Exit 0 means the current predicate expectation is satisfied. Exit 1 means the testcase does not match the desired behavior, and exit 2 indicates an unexpected script error.
