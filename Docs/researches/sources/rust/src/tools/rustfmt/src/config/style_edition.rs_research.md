# Research: sources/rust/src/tools/rustfmt/src/config/style_edition.rs

## Purpose

`style_edition.rs` defines the trait and macro used to select default config values based on rustfmt style edition.

## Important APIs and Data Structures

- `StyleEditionDefault` associates a generated unit option wrapper with its concrete `ConfigType` and default selector.
- `style_edition_default!` implements the trait for either a single default across all editions or a split default where 2024-and-newer uses a different value than 2015/2018/2021.

## Control Flow

For single-default options, the generated implementation ignores the style edition and returns the provided default expression. For split defaults, it matches `StyleEdition`: 2015, 2018, and 2021 use the legacy default; 2024 and provisional 2027 use the newer default.

## Dependencies

The file depends on `crate::config::StyleEdition`. It is used by `config_option_with_style_edition_default!` in `options.rs` and by the generated `Config::default_with_style_edition` implementation in `config_type.rs`.

## Integration Points

Every rustfmt option declared through `create_config!` refers to a unit wrapper implementing this trait. `Config::default_for_possible_style_edition` chooses the style edition, then this trait supplies each option's actual default value.

## Risks

The macro currently only models one edition split: `Edition2024` versus older defaults, with `Edition2027` grouped into the 2024 branch. More future style editions may require expanding the macro and all call sites. Because defaults are evaluated by expressions, defaults with allocation or state should remain cheap and deterministic.

## Test/Build Signals

Unit tests verify both all-edition defaults and 2024/newer split defaults. Config dump tests in `config/mod.rs` provide broader coverage by checking full default TOML output for default and 2024 style editions.
