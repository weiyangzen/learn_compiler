# Research: sources/rust/src/tools/clippy/clippy_lints/src/wildcard_imports.rs

## Purpose
This file implements `ENUM_GLOB_USE` and `WILDCARD_IMPORTS`, lints for `use Enum::*` and broader wildcard imports.

## Important APIs/Data Structures
- `WildcardImports` stores `warn_on_all` and configured allowed path segments.
- `check_exceptions` handles prelude imports, configured allowed segments, macro expansions, and `super::*` in tests.
- Helpers identify prelude, super-only, and config-allowed import paths.

## Control Flow
The pass skips test crates and external macros. Unless `warn_on_all` is set, it only checks imports visible to their own module. For glob use items, it consults rustc's `glob_map` to get actually used imports, skips empty and underscore cases, computes the source span including odd formatting and nested braces, builds an explicit import list suggestion, and chooses the enum-specific lint if the glob resolves to an enum in the value namespace.

## Dependencies
It uses Clippy config, test detection, snippet helpers, rustc resolution data, HIR use items, visibility, `FxHashSet`, and `kw` symbols.

## Integration Points
The lint is late because it relies on resolved glob imports and visibility. It coordinates with rustc's `unused_imports` by not linting empty glob maps.

## Risks
Suggestions cannot include macros imported through the glob and can create `unused_imports` if explicit imports overlap. Span handling for unusual formatting is delicate, especially braced globs and empty source path spans.

## Test/Build Signals
Tests should cover enum globs, module globs, prelude exceptions, configured exceptions, `super::*` in tests, public reexports, empty glob maps, underscore imports, nested import trees, and odd spacing. Build failures may follow rustc resolution map changes.
