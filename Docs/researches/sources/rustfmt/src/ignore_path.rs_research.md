# Research: sources/rustfmt/src/ignore_path.rs

## Purpose

This file converts rustfmt ignore configuration into a reusable matcher for deciding whether real files should be skipped. It uses the `ignore` crate's gitignore implementation so rustfmt ignore patterns behave like gitignore-style path rules.

## Important APIs and Data Structures

- `IgnorePathSet` wraps `ignore::gitignore::Gitignore`.
- `IgnorePathSet::from_ignore_list` builds a matcher from configured ignore paths.
- `IgnorePathSet::is_match` checks whether a `FileName` should be ignored.

## Control Flow

`from_ignore_list` creates a `GitignoreBuilder` rooted at the `rustfmt.toml` path, adds each configured ignore entry as a line, builds the matcher, and returns it. `is_match` never ignores stdin and checks real paths with `matched_path_or_any_parents(...).is_ignore()`.

## Dependencies

The module depends on the external `ignore` crate and internal config types `FileName` and `IgnoreList`.

## Integration Points

The parse session and high-level formatting flow use ignore matching to skip configured files or child modules. The matcher is rooted relative to the config path supplied by `IgnoreList::rustfmt_toml_path`.

## Risks

`from_ignore_list` unwraps each ignore path with `to_str().unwrap()`, so non-UTF-8 configured paths can panic. Matching real files through parent-aware gitignore semantics can ignore whole directories, which is intended but important for callers to understand. Stdin is always formatted regardless of ignore rules.

## Test and Build Signals

The file has nightly-only tests for basic ignore patterns and negated ignore patterns. These tests verify matching against nested paths and exception rules. Build coverage ensures compatibility with the `ignore` crate API.
