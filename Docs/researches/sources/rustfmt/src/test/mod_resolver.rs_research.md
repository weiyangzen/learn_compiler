# Research: sources/rustfmt/src/test/mod_resolver.rs

## Purpose
This test module verifies that rustfmt's module resolver finds and formats out-of-line modules in several nested layouts, including inline modules inside out-of-line files, skipped subtrees, test submodules, and fallback resolution relative to the current directory.

## Important APIs/Data Structures
- `verify_mod_resolution(input_file_name, exp_misformatted_files)` is the shared assertion helper.
- `Session::<io::Stdout>::new` and `Session::format(Input::File(...))` drive real formatting runs.
- `FormatReport.internal` is inspected for `FileName::Real(PathBuf)` entries that identify files with formatting errors/diffs.

## Control Flow
Each test names an entry Rust file and the files expected to be discovered as misformatted. The helper loads config via `read_config`, formats the entry file, borrows the report's internal error map, and asserts that every expected child module path appears.

## Dependencies
The tests depend on `super::read_config`, `crate::{FileName, Input, Session}`, standard `io`, and the path fixtures under `tests/mod-resolver`. They exercise module-resolution code indirectly rather than importing resolver internals.

## Integration Points
This file connects rustfmt's session-level formatting API to mod-resolver fixture directories for issues 4874, 5063, 5065, 5119, and 5198. It complements the fixture source files by checking discovery through report output.

## Risks
Assertions only check for expected files, not the full absence of unexpected files. Path normalization and relative path layout are important because report keys must match literal fixture paths. If formatting output changes so a fixture is no longer misformatted, discovery may still work but the test would stop seeing the expected report entry.

## Test/Build Signals
The signal is the Rust test suite: a pass means each entry file produced report entries for the expected resolved modules; failure indicates missing module traversal, changed fixture formatting, config-loading failure, or execution error from `Session::format`.
