# Research: sources/rust/src/tools/run-make-support/src/string.rs

## Purpose
This module provides string and invalid-UTF-8 assertion helpers for run-make tests.

## Important APIs/Data Structures
Public helpers include `invalid_utf8_contains`, `invalid_utf8_not_contains`, and `count_regex_matches_in_files_with_extension`.

## Control Flow
Invalid UTF-8 helpers use lossy conversion or byte-oriented handling to check content. Regex-count helpers scan files with a chosen extension and count matches using the crate's regex support.

## Dependencies
It depends on filesystem/path helpers, regex support, and assertion helpers.

## Integration Points
Tests use these helpers when compiler outputs or generated files may contain invalid UTF-8 or when checking repeated textual patterns across output files.

## Risks
Lossy conversion can obscure exact byte distinctions. Recursive or extension-based scans must match caller expectations to avoid undercounting or overcounting.

## Test/Build Signals
No direct tests in this file. Downstream tests validate by asserting expected string/regex observations.
