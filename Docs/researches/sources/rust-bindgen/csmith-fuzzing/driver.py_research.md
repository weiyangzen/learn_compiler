# Research: sources/rust-bindgen/csmith-fuzzing/driver.py

## Purpose
This Python driver continuously generates Csmith headers, runs bindgen through `predicate.py`, and reports any case where bindgen, rustc compilation, or layout tests fail.

## Important APIs/data structures
The script defines CLI flags for continuing after failures, Csmith args, bindgen args, and creduce usage. Important helpers include `run_logged`, `creduce`, `creduce_with_predicate_flags`, and `print_issue_template`. Regexes detect rustc errors and layout-test failures.

## Control flow
`main` sets backtraces, normalizes bindgen args, loops forever generating a temporary header with `csmith`, invokes `predicate.py`, deletes passing inputs, and on failure prints the input, optionally reduces it, emits an issue template, and either exits or continues.

## Dependencies
It depends on Python 3, `csmith`, `predicate.py`, optional `creduce`, Cargo/bindgen via the predicate, and temporary files.

## Integration points
It composes Csmith fuzz generation with the predicate's bindgen/rustc/layout pipeline and creates ready-to-file bindgen issue reports.

## Risks
The fuzz loop is unbounded. Reduction heuristics only recognize rustc error lines and layout-test failure names. Command strings passed into generated shell predicates must remain correctly quoted.

## Test/build signals
Passing iterations exit zero from the predicate and delete temp files. Failures include the failing header, predicate command, combined output, and optional reduced testcase.
