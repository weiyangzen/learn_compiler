# Research: sources/rust/src/tools/tidy/src/rustdoc_json.rs

## Purpose

`rustdoc_json.rs` checks that changes to `src/rustdoc-json-types` update `FORMAT_VERSION` and its `Latest feature:` comment consistently.

## Important APIs and Data Structures

The public API is `check(src_path, tidy_ctx)`. Constants include `RUSTDOC_JSON_TYPES`. It uses `tidy_ctx.base_commit`, `crate::files_modified`, `crate::git_diff`, and simple diff-line parsing for `FORMAT_VERSION`.

## Control Flow

If there is no base commit, the check emits a verbose skip message. If `src/rustdoc-json-types` was not modified relative to the base commit, it returns. Otherwise it reads the Git diff, tracks added/removed `FORMAT_VERSION` lines and added `Latest feature:` lines, errors if one was updated without the other, and verifies the new numeric version is exactly old version plus one.

## Dependencies

Dependencies are Git diff availability, tidy diagnostics, `std::str::FromStr`, and the exact source text pattern `pub const FORMAT_VERSION: u32 = ...;`.

## Integration Points

`main.rs` runs this check with `src_path`. It is tied to PR/CI workflows where `base_commit` is configured and to rustdoc JSON format-version policy.

## Risks

The diff parser is textual and recognizes only specific line starts. It can miss refactors that change formatting or move the constant. Without a base commit, the check is skipped, so local direct runs may not catch the policy violation.

## Test and Build Signals

CI tidy with a base commit is the strongest signal. Failures mention mismatched `FORMAT_VERSION` and `Latest feature:` updates or invalid non-incremental version bumps.
