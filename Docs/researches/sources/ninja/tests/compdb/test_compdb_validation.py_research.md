# Research: sources/ninja/tests/compdb/test_compdb_validation.py

## Purpose
This Python integration test verifies that Ninja compilation database tools exclude validation-only edges introduced through `|@` validation dependencies.

## Important APIs/data structures
The test class is `CompdbValidationTest`. Helpers `_run_compdb` and `_run_compdb_targets` write `build.ninja`, invoke `./ninja -t compdb` or `./ninja -t compdb-targets`, assert success, and parse JSON output.

## Control flow
Tests construct small build plans with `cc`, `validate`, and `link` rules. They check that pure validation edges do not appear in command lists, that rule filtering by `validate` returns no entries, that regular build edges still appear, that `compdb-targets` also excludes validation-only edges, and that an output used both as validation and regular input remains included.

## Dependencies
The file depends on Python `json`, `os`, `subprocess`, `tempfile`, `unittest`, and `shutil` in teardown. It requires a built `./ninja` executable and valid JSON from the compdb tools.

## Integration points
This targets Ninja's tool mode implementation for `compdb` and `compdb-targets`, as well as graph classification of validation dependencies. It protects downstream IDE/compiler tooling from receiving validation commands.

## Risks
The tests assume exact JSON fields such as `command` and `output`. They do not execute the declared compile commands; they only inspect generated compdb output. A failure to parse JSON will surface as a test error after the subprocess has already been asserted successful.

## Test/build signals
Passing this file signals that validation-only edges are filtered consistently while regular build edges and mixed-use outputs remain present in compilation databases.
