# Research: sources/rust/src/tools/tidy/src/ui_tests.rs

## Purpose

`ui_tests.rs` enforces hygiene rules for UI test directories: no new top-level UI tests, no stray or empty expected-output files, only expected file extensions, descriptive test names instead of issue-number-only names, and synchronization between `tests/ui/README.md` and actual UI subdirectories.

## Important APIs and Data Structures

The public API is `check(root_path, tidy_ctx)`. Helpers include `deny_new_top_level_ui_tests`, `recursively_check_ui_tests`, `collect_ui_tests_subdirs`, `check_unexpected_extension`, `check_stray_output_snapshot`, `check_empty_output_snapshot`, and `deny_new_nondescriptive_test_names`. `ISSUES_TXT_HEADER` and embedded `issues.txt` form the allow-list for legacy issue-only names.

## Control Flow

`check` loads and validates the sorted issue allow-list, rejects files directly under `tests/ui`, recursively scans `tests/ui` and `tests/ui-fulldeps`, and tracks allow-list entries that were not observed. In bless mode, it rewrites `issues.txt` without stale entries; otherwise stale entries become errors. It also parses documented UI subdirectories from `tests/ui/README.md`, compares them to filesystem directories, checks sorting, and reports differences.

## Dependencies

The module depends on filesystem APIs, `ignore::WalkBuilder`, `BTreeSet`, `crate::diagnostics`, `crate::walk::walk_no_read`, embedded `issues.txt`, and embedded `tests/ui/README.md`.

## Integration Points

`main.rs` runs this with the repository root. The file is tightly integrated with compiletest output naming, UI test documentation, and the legacy issue-name migration policy.

## Risks

Bless mode mutates `src/tools/tidy/src/issues.txt`. The extension exception list and issue-name allow-list require maintenance. Because `include_str!` embeds `tests/ui/README.md`, changing that file affects tidy at compile time in normal Rust builds.

## Test and Build Signals

`x test tidy` reports top-level UI tests, unexpected extensions, stray or empty snapshots, stale issue-list entries, new issue-only names, and README/filesystem subdirectory mismatches. `x test tidy --bless` updates stale issue-list data.
