# Research: sources/rust/src/tools/clippy/clippy.toml

## Purpose

This is Clippy's self-lint configuration. It tunes selected lints for the Clippy codebase and disallows direct rustc diagnostic APIs that omit Clippy documentation links.

## Important APIs and Data Structures

Configuration keys include `avoid-breaking-exported-api`, `check-inconsistent-struct-field-initializers`, `lint-commented-code`, and `[[disallowed-methods]]` entries with `path` and `reason`.

## Control Flow

When Clippy runs on its own repository, `clippy_config` discovers and parses this file. The configured values alter lint behavior and cause `disallowed_methods` to warn on direct rustc diagnostic calls.

## Dependencies

It depends on Clippy's configuration schema in `clippy_config`, particularly support for `disallowed-methods` with reasons and the named boolean configuration keys.

## Integration Points

The file feeds dogfood tests, CI, and developer `cargo clippy` runs. It encodes project policy that Clippy diagnostics should use `clippy_utils::diagnostics` wrappers.

## Risks

Invalid keys or stale method paths can produce configuration diagnostics or missed policy checks. Disabling exported API protection changes linting tradeoffs for this internal codebase.

## Test and Build Signals

Signals include dogfood passing, no configuration parse errors, and warnings emitted if disallowed rustc diagnostic methods are introduced.
