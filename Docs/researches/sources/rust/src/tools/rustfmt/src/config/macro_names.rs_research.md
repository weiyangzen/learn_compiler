# Research: sources/rust/src/tools/rustfmt/src/config/macro_names.rs

## Purpose

`macro_names.rs` provides config data types for selecting macro invocations whose bodies should be skipped by rustfmt.

## Important APIs and Data Structures

- `MacroName` wraps a macro name string and implements display, serde, ordering, equality, hashing, and conversion into `String`.
- `MacroSelector` is either `Name(MacroName)` or `All`, where `All` is represented by `"*"`.
- `MacroSelectors` is a vector wrapper used as the actual config value.
- `MacroSelectorsError` wraps JSON parsing errors for the test/override string parser.

## Control Flow

Serde deserialization of a single selector reads a string and delegates to `FromStr`. `MacroSelector::from_str` maps `"*"` to `All` and all other strings to named selectors. `MacroSelectors::from_str` parses a JSON array of strings and converts each element to a selector, enabling generated `Config::override_value` to accept CLI/test string values.

## Dependencies

The module uses `serde`, `serde_json`, `thiserror`, and `itertools::Itertools` for display formatting. It is wired into `ConfigType` and `options.rs` as the type behind `skip_macro_invocations`.

## Integration Points

The generated config option `skip_macro_invocations` exposes `MacroSelectors` to macro formatting code. Callers can check selectors to skip all macro invocations or only invocations matching configured names.

## Risks

Selector parsing is intentionally permissive for names: every string except `"*"` becomes a literal macro name. That avoids parse failures but means validation must happen at use sites if stronger name rules are ever needed. The `FromStr` path expects JSON array syntax, not a comma-separated CLI list.

## Test/Build Signals

Unit tests cover JSON parsing of named and wildcard selectors and the display output. Broader signals are config parsing tests for `skip_macro_invocations` and rustfmt macro-formatting tests that verify selected invocations remain unformatted.
