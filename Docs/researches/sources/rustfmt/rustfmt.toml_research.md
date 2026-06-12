# Research: sources/rustfmt/rustfmt.toml

## Purpose
Defines repository-level rustfmt configuration for formatting the rustfmt project itself.

## Important APIs/data structures
Sets `error_on_line_overflow = true`, `error_on_unformatted = true`, `style_edition = "2024"`, and `overflow_delimited_expr = false`.

## Control flow
There is no executable control flow. rustfmt reads these options when formatting files under the repository.

## Dependencies
Depends on rustfmt's config parser and support for style edition 2024 and the listed unstable/formatting options.

## Integration points
Used by rustfmt invocations in development and CI, including `cargo fmt` checks run by `ci/src/integration.rs`.

## Risks
Strict overflow/unformatted settings turn formatting limitations into errors. The style edition setting can change formatting expectations across tests and generated snapshots.

## Test/build signals
Formatting checks should fail if any project file cannot be formatted under these options or exceeds configured constraints.
