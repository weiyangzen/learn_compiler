# Research: sources/rustfmt/src/config/style_edition.rs

## Purpose
`style_edition.rs` provides the trait and macro used to define default config values that vary by rustfmt style edition.

## Important APIs/data structures
`StyleEditionDefault` associates a generated unit struct with its actual config value type and returns the default for a supplied `StyleEdition`. The exported `style_edition_default!` macro implements either one default for all editions or separate defaults for Edition2024-and-newer versus older editions.

## Control flow
For the single-default macro form, every style edition returns the same value. For the Edition2024 form, style editions 2015, 2018, and 2021 return the older default, while 2024 and 2027 return the newer default.

## Dependencies
The file depends on `crate::config::StyleEdition` and is consumed by the macros in `options.rs` and `config_type.rs`.

## Integration points
`options.rs` uses `config_option_with_style_edition_default!`, which delegates to this macro for every config option. `create_config!` calls `StyleEditionDefault::style_edition_default` to build `Config::default_with_style_edition`.

## Risks
The macro currently has only an Edition2024 branch and treats Edition2027 like Edition2024. When future style editions get distinct defaults, this macro and all callers need extension. Since defaults are generated through unit structs, missing implementations become compile-time failures but incorrect edition grouping can silently change formatting.

## Test/build signals
Inline tests verify all-edition defaults and old-versus-2024 defaults, including Edition2027 using the 2024 branch.
