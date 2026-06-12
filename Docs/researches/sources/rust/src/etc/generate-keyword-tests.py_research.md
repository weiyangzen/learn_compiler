# Research: sources/rust/src/etc/generate-keyword-tests.py

## Purpose

This script generates Rust parser UI tests that verify reserved keywords cannot be used as identifiers. It accepts keywords as command-line arguments and writes one read-only `.rs` test file per keyword into the parser UI test directory.

## Important APIs/Data Structures

- `template` is the generated Rust source text. It contains a `let <keyword> = "foo";` statement annotated with the expected parser error.
- `test_dir` resolves to `../test/ui/parser` relative to the script directory.
- For each keyword argument, `test_file` is named `keyword-<kw>-as-identifier.rs`.
- `os.chmod(..., stat.S_IWUSR)` makes an existing file writable before replacing it.
- `os.chmod(..., stat.S_IRUSR | stat.S_IRGRP | stat.S_IROTH)` marks the generated file read-only after writing.

## Control Flow

The script computes the parser test directory, then iterates over `sys.argv[1:]`. For each keyword, it computes the target filename. If the file already exists, it grants user write permission so the file can be overwritten. It writes the template with the keyword inserted into the command comment, identifier position, and expected-error text. Finally, it marks the file read-only.

## Dependencies

- Python runtime selected by `/usr/bin/env python`.
- Standard library modules `sys`, `os`, and `stat`.
- The Rust source tree layout where `src/etc` is adjacent to `src/test/ui/parser` through `../test/ui/parser`.
- Compiletest UI error annotation syntax.

## Integration Points

- Used manually by Rust contributors when adding or updating parser keyword tests.
- Produces files consumed by Rust's UI test harness.
- Encodes the expected diagnostic text for keyword-as-identifier parse failures.

## Risks

- Keyword strings are interpolated into filenames and Rust source without validation; unusual arguments could produce invalid filenames or tests.
- The expected diagnostic text is fixed. If parser diagnostics change, generated tests must be updated.
- Read-only output is intentional but can surprise editing workflows.
- The shebang uses `python`, so the runtime may be Python 2 or Python 3 depending on the environment; the current code is simple enough for both.

## Test/Build Signals

- Smoke validation is running the script with a sample keyword and checking that the corresponding file is created in the parser UI test directory.
- Real validation is running the generated UI tests through Rust's test harness and confirming the annotated error matches compiler output.
- File permission changes are part of expected behavior and should be checked if regeneration tooling depends on write access.
