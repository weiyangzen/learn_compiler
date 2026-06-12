# Research: sources/rustfmt/src/config/mod.rs

## Purpose
`config/mod.rs` is the root of rustfmt configuration. It declares the authoritative option list, exports config-related types, serializes partial configs to TOML, chooses style-edition defaults, loads config files, applies CLI options, and validates required rustfmt versions.

## Important APIs/data structures
The module invokes `create_config!` to generate `Config` and `PartialConfig` with all user-facing, unstable, deprecated, control, and hidden options. It exports `FileLines`, `FileName`, `Range`, `MacroSelector`, and all option enums.

`ToTomlError` wraps TOML serialization errors. `PartialConfig::to_toml` omits non-user-facing and deprecated hidden fields. `Config` adds hand-written methods including `default_for_possible_style_edition`, `version_meets_requirement`, `from_toml_path`, `from_resolved_toml_path`, `from_toml`, and `from_toml_for_style_edition`. `load_config` is the top-level loader.

## Control flow
Style defaults follow precedence: explicit `style_edition`, then legacy `version`, then syntax `edition`, then 2015 defaults. TOML loading parses to `toml::Value`, warns on unknown keys, deserializes into `PartialConfig`, locates the config file parent directory, then fills a default `Config` while applying stability gates and derived settings.

`load_config` first extracts explicit config path and edition/style/version overrides from `CliOptions`. If an explicit config path exists it loads that file; otherwise it searches from the input path upward, then home, then the user config directory. If no file is found it returns defaults. CLI options are applied after file/default resolution.

`check_semver_version` parses the required and actual versions with `semver`, then rewrites bare comparator labels from semver's default caret semantics to exact matching before evaluating.

## Dependencies
The module depends on std filesystem and IO APIs, `dirs`, `anyhow` context for metadata errors, `semver`, `toml`, `thiserror`, and all sibling config modules.

## Integration points
The rest of rustfmt obtains configuration through `load_config` or the generated `Config` API. Emitters, comment formatting, list formatting, import formatting, parser behavior, and CLI behavior all consume options declared here. Build metadata `CARGO_PKG_VERSION` is used for the default and required-version checks.

## Risks
The option list in this file is authoritative and tightly coupled to generated code, docs output, serialization, and defaults. Unknown TOML keys only warn when deserialization succeeds. Config search has filesystem-dependent behavior and canonicalizes paths, so symlinks and missing directories can affect results. Deprecation aliases and derived settings are implemented in the macro by string matching option names.

## Test/build signals
The large inline test module covers generated setters, used option TOML, docs output, default dumps, style-edition defaults, stable/nightly gating, deprecated aliases, width heuristic clamping, macro selector overrides, and required-version range matching. Full build validation should include rustfmt CLI config-discovery tests because search order is filesystem-sensitive.
