# Research: sources/rust/src/tools/compiletest/src/runtest/rustdoc.rs

## Purpose
This module implements rustdoc HTML tests. It generates documentation for a test file and validates the output using either doctest line-number checks or the `htmldocck.py` checker.

## Important APIs/Data Structures
- `TestCx::run_rustdoc_html_test` is the mode entry point.
- It uses `DocKind::Html` with the shared `document` helper.
- `check_test_line_numbers_match` selects the specialized doctest-name validation path.

## Control Flow
The runner rejects revisions, recreates the output directory, runs rustdoc, and fails on rustdoc errors. If line-number checking is requested, it passes the rustdoc result into `check_rustdoc_test_option`. Otherwise it runs `src/etc/htmldocck.py` with the output directory and source file, adding `--bless` when configured.

## Dependencies
The file depends on `std::process::Command`, shared `remove_and_create_dir_all`, `DocKind`, and `TestCx`. External dependencies are rustdoc and Python.

## Integration Points
It is dispatched by `TestMode::RustdocHtml`. Documentation command construction, auxiliary docs, unique output dirs, compile flags, and doc flags are centralized in `runtest.rs`.

## Risks
- Revisions are unsupported and asserted against.
- HTML structure changes can require broad `htmldocck` fixture updates.
- Bless mode delegates expected-output updates to the Python checker.

## Test/Build Signals
Passing tests require successful rustdoc execution and either successful doctest line-number validation or successful `htmldocck.py` execution.
