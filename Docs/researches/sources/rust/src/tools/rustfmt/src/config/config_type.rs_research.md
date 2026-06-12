# Research: sources/rust/src/tools/rustfmt/src/config/config_type.rs

## Purpose

`config_type.rs` defines the trait and macro machinery that turns rustfmt's declarative option list into concrete `Config`, `PartialConfig`, setter, accessor, validation, documentation, and defaulting APIs.

## Important APIs and Data Structures

- `ConfigType` supplies documentation hints and stability checks for option values.
- Primitive and compound implementations cover `bool`, `usize`, `isize`, `String`, `FileLines`, `MacroSelectors`, `WidthHeuristics`, and `IgnoreList`.
- `create_config!` generates `Config`, `PartialConfig`, `ConfigSetter`, `CliConfigSetter`, `ConfigWasSet`, and `CliConfigWasSet`.
- Generated methods include option accessors, `default_with_style_edition`, `set`, `set_cli`, `was_set`, `was_set_cli`, `fill_from_parsed_config`, `used_options`, `all_options`, `override_value`, `print_docs`, and `is_default`.
- `is_stable_option_and_value` centralizes nightly/stable filtering for unstable options and unstable enum variants.

## Control Flow

The macro receives option names, style-edition-default wrapper types, stability booleans, and docs. It stores each option as a tuple containing access tracking, user-set tracking, value, option stability, and CLI-set tracking. Parsed TOML values are merged by `fill_from_parsed_config`, but only after `is_stable_option_and_value` allows them for the current channel.

Manual setters update the raw value and run special post-processing for width heuristics and deprecated aliases. `override_value` parses string values used by CLI/tests, sets the option regardless of nightly stability, and then runs the same dependent-option fixups. Accessors mark options as used so `used_options` can emit only consulted values.

## Dependencies

The macro depends on `serde` for partial config serialization/deserialization, `StyleEditionDefault` for per-edition defaults, and option support types from `file_lines`, `macro_names`, and `options`. Stability logic depends on `crate::is_nightly_channel!()`.

## Integration Points

`config/mod.rs` invokes `create_config!` with the authoritative option list. All rustfmt formatting code consumes the generated `Config` accessors. CLI plumbing uses `set_cli` and `override_value`, while config dumping and docs use `all_options`, `used_options`, `to_toml`, and `print_docs`.

## Risks

Because this macro defines the shape of `Config`, option tuple-field ordering is fragile and implicit. Any new dependent option must be added to the post-set match arms or derived values can go stale. Stable-channel filtering applies to TOML but not to CLI override values, which is intentional but easy to misunderstand. Access tracking through `Cell<bool>` means simply reading an option changes `used_options` output.

## Test/Build Signals

Tests in `config/mod.rs` exercise generated setters, `was_set`, docs, TOML dumps, width heuristic clamping, unstable option behavior, deprecated aliases, and override parsing. Build failures in this file often surface as missing generated accessors or serialization traits for newly added config types.
