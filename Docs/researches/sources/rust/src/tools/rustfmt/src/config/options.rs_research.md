# Research: sources/rust/src/tools/rustfmt/src/config/options.rs

## Purpose

`options.rs` defines rustfmt's option value types: formatting enums, emit modes, width heuristics, ignore lists, CLI option abstraction, Rust edition types, style-edition types, and per-style-edition default wrapper structs.

## Important APIs and Data Structures

- Config enums include `NewlineStyle`, `BraceStyle`, `ControlBraceStyle`, `IndentStyle`, `Density`, `TypeDensity`, `Heuristics`, `GroupImportsTactic`, `ImportGranularity`, `HexLiteralCase`, `FloatLiteralTrailingZero`, `ReportTactic`, `EmitMode`, `Color`, `Version`, `Verbosity`, `Edition`, `MatchArmLeadingPipe`, and `StyleEdition`.
- `WidthHeuristics` stores derived width knobs and provides `null`, `set`, and `scaled`.
- `IgnoreList` stores ignored paths and the rustfmt.toml path used as their base.
- `CliOptions` defines how frontends apply CLI-supplied values to a `Config`.
- `config_option_with_style_edition_default!` creates unit wrapper structs used by `create_config!`.

## Control Flow

Most enums are annotated with `#[config_type]`, which generates parsing, display, serde, and config-type metadata. `Density::to_list_tactic` maps density settings into list tactics. `WidthHeuristics::scaled` derives small-width settings from `max_width`, while `null` and `set` implement "off" and "max" heuristic modes.

`IgnoreList` deserializes from a sequence of paths and later receives the config directory through `add_prefix`. `Edition` and `StyleEdition` convert to `rustc_span::edition::Edition`, with `StyleEdition::Edition2027` temporarily mapped to Rust 2024 until compiler support exists. Style-edition default wrappers connect raw config value types to default expressions consumed by `create_config!`.

## Dependencies

This file depends on `rustfmt_config_proc_macro::config_type`, serde traits, `itertools`, filesystem path types, `FileLines`, `MacroSelectors`, list config enums, and `Config` for `CliOptions::apply_to`.

## Integration Points

`config/mod.rs` imports all option types and uses the wrapper structs in its option declarations. Formatting modules use these enums to choose line endings, imports behavior, list layout, braces, indentation, comments, macro formatting, emitters, and more. CLI implementations implement `CliOptions` to feed these values into config loading.

## Risks

These types form rustfmt's public config schema, so serialized names, defaults, and stability annotations are compatibility-sensitive. `WidthHeuristics::from_str` and `IgnoreList::from_str` intentionally reject parsing, which is valid only because they are not normal CLI string values. Edition/style-edition ordering has custom 2027 handling that must be revisited when the compiler adds a native edition.

## Test/Build Signals

The local `style_edition_comparisons` test verifies custom ordering. Broader config tests verify TOML serialization, defaults, width heuristic calculations, and enum parsing. Build failures usually indicate a new option type lacks `ConfigType`, serde, display, or style-edition default support.
