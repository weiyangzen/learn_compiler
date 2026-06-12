# Research: sources/rust-clippy/clippy_lints/src/wildcard_imports.rs

## Purpose

`wildcard_imports.rs` implements `ENUM_GLOB_USE` and `WILDCARD_IMPORTS`. It warns on `use Enum::*` and broader wildcard imports, with configurable exceptions for preludes, tests, public reexports, and allowed path segments.

## Important APIs and Data Structures

- `WildcardImports` stores `warn_on_all` and configured `allowed_segments`.
- `check_exceptions()` centralizes exception handling.
- Helper predicates identify prelude imports, `super::*` in tests, and user-allowed segments.
- The pass uses rustc's `glob_map` to enumerate actually used names from a glob import.

## Control Flow

`check_item()` skips test crates and external macros. Unless `warn_on_all` is enabled, it ignores imports visible beyond the containing module. For glob imports with used names, it computes a replacement span that handles normal and braced glob forms, builds an explicit import list from `glob_map`, selects the enum-specific lint if the value namespace resolves to an enum, and emits a suggestion.

## Dependencies

The lint depends on Clippy configuration, test detection, snippets, rustc HIR use items, resolution `glob_map`, visibility metadata, namespace resolution, byte-span manipulation, and `FxHashSet`.

## Integration Points

It is a late item lint that builds on rustc's name resolution results. It integrates with configuration for allowed wildcard imports and with Clippy's public API policy by ignoring public imports unless configured otherwise.

## Risks

Suggestions may miss macros imported by the glob, and explicit imports can trigger new `unused_imports` warnings. Replacement span calculation must handle unusual formatting and nested import syntax. `glob_map` only includes used imports, so behavior depends on rustc resolution details.

## Test and Build Signals

Tests should cover enum globs, module globs, prelude exceptions, `super::*` inside tests, public reexports, `warn_on_all`, allowed segments, braced imports, underscore imports, macro-import caveats, and formatting variants. Build signals include resolution map and HIR use-kind stability.
