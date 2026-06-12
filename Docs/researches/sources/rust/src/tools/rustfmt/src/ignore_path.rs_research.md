# Research: sources/rust/src/tools/rustfmt/src/ignore_path.rs

## Purpose

This file wraps the `ignore` crate's gitignore matcher to implement rustfmt's configured ignore paths. It turns the `ignore` entries from config into a reusable path set and answers whether a rustfmt `FileName` should be skipped.

## Important APIs/Data Structures

- `IgnorePathSet`: holds an `ignore::gitignore::Gitignore`.
- `IgnorePathSet::from_ignore_list`: builds a gitignore matcher from `IgnoreList`.
- `IgnorePathSet::is_match`: returns whether a `FileName` is ignored.

## Control Flow

`from_ignore_list` creates a `GitignoreBuilder` rooted at the rustfmt config path, adds each configured ignore entry as a line, builds the matcher, and returns it. `is_match` never ignores stdin, and for real paths delegates to `matched_path_or_any_parents(p, false).is_ignore()`.

## Dependencies

The file depends on the external `ignore` crate and rustfmt config types `FileName` and `IgnoreList`.

## Integration Points

The parse/session layer exposes ignore matching to the formatting pipeline, and `formatting.rs` uses it through `FormatContext::ignore_file` and `should_skip_module`. It is part of rustfmt's module skip decisions for non-stdin inputs.

## Risks

- `ignore_path.to_str().unwrap()` assumes configured ignore paths are valid UTF-8.
- Matching uses gitignore semantics, including parent matching and negation, which may differ from simple glob expectations.
- The builder root comes from `rustfmt_toml_path`; incorrect config path context changes relative ignore behavior.

## Test/Build Signals

Local nightly-only tests cover basic ignores (`foo.rs`, `bar_dir/*`) and negated ignore patterns (`!bar_dir/*/what.rs`) against `FileName::Real` paths. There is explicit behavior that `FileName::Stdin` is never ignored.
