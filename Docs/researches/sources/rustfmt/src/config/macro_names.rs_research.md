# Research: sources/rustfmt/src/config/macro_names.rs

## Purpose
`macro_names.rs` models the `skip_macro_invocations` configuration value, allowing rustfmt to select specific macro invocation names or all macros.

## Important APIs/data structures
`MacroName` is a string newtype with display and conversion into `String`. `MacroSelector` is either `Name(MacroName)` or `All`, displayed as the name or `*`. `MacroSelectors` wraps a vector of selectors and is the config-level value.

`MacroSelectorsError` wraps serde_json parse failures for string override parsing.

## Control flow
`MacroSelector::from_str` treats `"*"` as `All` and every other string as a concrete macro name. `Deserialize` for `MacroSelector` deserializes a string and delegates to `FromStr`. `MacroSelectors::from_str` parses a JSON string array, converts each element to a selector, and returns the vector wrapper. Display joins selectors with `, `.

## Dependencies
The file uses serde, serde_json, thiserror, itertools formatting helpers, and standard `fmt`/`str`.

## Integration points
`options.rs` defines the default `SkipMacroInvocations` config option as `MacroSelectors::default`. `config_type.rs` gives the type a docs hint and `Config::override_value` can parse it from JSON text. Macro formatting code can inspect the vector to decide whether to skip formatting a macro invocation.

## Risks
`MacroSelector::from_str` is intentionally infallible, so invalid or unusual macro names are accepted rather than validated. `MacroSelectors::from_str` requires JSON array syntax rather than a comma-separated string, which matters for CLI override callers. Matching semantics for module-qualified macros are not defined in this file.

## Test/build signals
Inline tests cover parsing `["foo", "*", "bar"]` and display output `foo, *, bar`. Formatter integration tests are needed to prove selector matching against actual macro invocations.
