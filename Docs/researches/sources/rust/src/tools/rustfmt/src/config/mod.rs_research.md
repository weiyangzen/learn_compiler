# Research: sources/rust/src/tools/rustfmt/src/config/mod.rs

## Purpose

`config/mod.rs` is rustfmt's central configuration module. It declares every rustfmt option, re-exports config types, loads TOML files, resolves search paths, merges CLI overrides, enforces style-edition precedence, and validates required rustfmt versions.

## Important APIs and Data Structures

- `create_config!` invocation is the authoritative option list and generates `Config` plus `PartialConfig`.
- Re-exports include `FileLines`, `FileName`, `Range`, `MacroSelector`, and all option enums/types.
- `PartialConfig::to_toml` and `to_parsed_config` serialize/densify partial options while filtering hidden or deprecated entries.
- `Config::default_for_possible_style_edition`, `from_toml_path`, `from_resolved_toml_path`, `from_toml_for_style_edition`, and `version_meets_requirement` are the main config construction APIs.
- `load_config`, `get_toml_path`, and `config_path` implement top-level loading behavior.
- `ToTomlError` wraps TOML serialization failures.

## Control Flow

`load_config` first inspects optional `CliOptions` for an explicit config path and style/version/edition overrides. Explicit config paths are loaded directly; otherwise rustfmt searches from the input path upward, then the home directory, then the user config directory. If no config is found, defaults are created with style-edition precedence: explicit `style_edition`, then legacy `version`, then parser `edition`, then 2015 defaults.

TOML loading parses to a generic table to warn about unknown keys, then deserializes to `PartialConfig`. `PartialConfig::to_parsed_config` creates a default `Config` for the selected style edition and fills parsed values, allowing `config_type.rs` to filter unstable settings and run dependent fixups. CLI options are applied last.

## Dependencies

The module depends on `config_type`, `file_lines`, `lists`, `macro_names`, `options`, and `style_edition`. External dependencies include `toml`, `semver`, `dirs`, `anyhow`, `thiserror`, and standard filesystem/path APIs.

## Integration Points

All rustfmt frontends call `load_config` or the lower-level `Config` constructors. Formatting modules consume generated `Config` accessors. Config documentation, config dumps, hidden control options, deprecated aliases, and nightly gating all flow through this module and its generated implementation.

## Risks

Config precedence is subtle because parser edition, style edition, and deprecated `version` overlap. Unknown keys are warnings, while parse failures are errors. Filesystem search order can select user-level config when no project config exists. The required-version check modifies semver's default caret interpretation so bare versions are exact, which must remain aligned with rustfmt's documented behavior.

## Test/Build Signals

The large test module covers generated config behavior, TOML dumps, style-edition defaults, unstable-channel gating, CLI-set tracking, deprecated aliases, width heuristics, macro selector overrides, required-version semantics, and semver edge cases. Build signals include successful generation of all option accessors and serde support for every user-facing config type.
