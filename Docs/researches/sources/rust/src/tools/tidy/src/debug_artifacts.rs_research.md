# Research: sources/rust/src/tools/tidy/src/debug_artifacts.rs

## Purpose

This tidy check prevents tests from enabling debug artifact generation through the `borrowck_graphviz_postflow` attribute.

## Important APIs and Data Structures

Important APIs are `check`, `GRAPHVIZ_POSTFLOW_MSG`, and the walk filters `filter_dirs` and `filter_not_rust`.

## Control Flow

`check` starts a path-scoped diagnostic check, walks Rust files under the test directory, scans each line, and reports any occurrence of `borrowck_graphviz_postflow` with file and line.

## Dependencies

Dependencies are tidy diagnostics and repository walking helpers. The check is intentionally simple string scanning over Rust source files.

## Integration Points

It integrates with tidy runs over test directories to avoid accidentally producing unnecessary graphviz/debug outputs during test execution.

## Risks

Risks include substring false positives in comments or documentation, but this is likely acceptable because the attribute should not appear in checked-in tests. Non-Rust files are skipped.

## Test and Build Signals

Signals are tidy errors containing the fixed debug-artifact message. A clean run indicates no scanned Rust test file contains the attribute string.
