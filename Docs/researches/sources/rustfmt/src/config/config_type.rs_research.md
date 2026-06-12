# Research: sources/rustfmt/src/config/config_type.rs

## Purpose
`config_type.rs` defines the generic contract for values that can live in rustfmt `Config`, and the `create_config!` macro that generates most of the concrete configuration API from the option list in `config/mod.rs`.

## Important APIs/data structures
`ConfigType` requires `doc_hint()` and provides `stable_variant()` for values whose individual enum variants may be unstable. Implementations cover primitive config types plus `FileLines`, `MacroSelectors`, `WidthHeuristics`, and `IgnoreList`.

`create_config!` generates `Config`, `PartialConfig`, `ConfigSetter`, `CliConfigSetter`, `ConfigWasSet`, and `CliConfigWasSet`. Each config field stores access tracking, user-set tracking, the typed value, option stability, and CLI-set tracking. The macro also generates getters, TOML fill logic, validation helpers, docs output, option override parsing, default construction, and derived-setting hooks.

`is_stable_option_and_value` gates TOML-provided unstable options and unstable variants based on the build channel.

## Control flow
Generated getters mark options as accessed. `fill_from_parsed_config` starts with defaults, copies each present TOML value only when option and value stability allow it, then recomputes dependent settings such as width heuristics, ignore prefixes, and deprecated aliases. `set()` and `set_cli()` mutate values and trigger the same derived-setting hooks; CLI setters additionally record CLI provenance.

`override_value` parses a string value for a named option, sets it without stability checks, and refreshes dependent settings. `used_options` emits only accessed values, while `all_options` emits every value. `print_docs` iterates over generated option metadata, omitting hidden options and optionally omitting unstable options.

## Dependencies
The macro depends on serde, `Cell`, `Path`, `Write`, `StyleEditionDefault`, option types from `options.rs`, and `ConfigType`. Stability checks depend on `crate::is_nightly_channel!`.

## Integration points
`config/mod.rs` invokes `create_config!` with the authoritative option list. `options.rs` and `style_edition.rs` provide the per-option unit types and default-value trait implementations consumed by the macro. CLI implementations call generated setters through `CliOptions::apply_to`.

## Risks
The generated tuple fields use positional meanings, which makes maintenance error-prone. Derived options are refreshed by matching stringified option names; adding or renaming config options can miss required hooks. `override_value` intentionally bypasses unstable-option checks, so behavior differs from TOML parsing. Width heuristic clamping emits to stderr and mutates related values, which can surprise code expecting independent field assignment.

## Test/build signals
Most tests for this macro live in `config/mod.rs` through a mock generated config and the real config. They cover stability gating, docs printing, TOML dumping, setters, CLI setters, deprecated aliases, width heuristics, and required-version checks.
