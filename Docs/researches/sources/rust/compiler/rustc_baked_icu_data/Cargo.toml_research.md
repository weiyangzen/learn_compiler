# Research: sources/rust/compiler/rustc_baked_icu_data/Cargo.toml

## Purpose
This manifest defines the `rustc_baked_icu_data` crate, which supplies pre-generated ICU4X data to rustc components needing locale data.

## Important APIs/Data Structures
- Package name is `rustc_baked_icu_data`, version `0.0.0`, edition `2024`.
- Dependencies are `icu_list`, `icu_locale`, `icu_provider`, and `zerovec`.
- `icu_locale` enables `compiled_data`; `icu_provider` enables `baked` and `sync`; `icu_list` disables default features.

## Control Flow
The manifest does not contain runtime control flow. It configures the dependency graph used when compiling `src/lib.rs` and generated data modules.

## Dependencies
The dependencies match the generated provider macros in `src/data/mod.rs` and the list-formatting data included from `list_and_v1.rs.data`. Feature selection is important because the generated code expects baked provider support and compiled locale constants.

## Integration Points
The crate integrates with the compiler workspace as a local rustc crate. Other compiler crates can depend on it to obtain `BakedDataProvider` and supported locale constants without invoking ICU data generation at build time.

## Risks
ICU4X version changes can invalidate generated baked data or macro names. Disabling default features limits footprint but can break generated code if new generated data expects additional feature flags. Manifest dependency ordering is protected by tidy comments.

## Test/Build Signals
The key signal is compiling this crate after ICU4X or generated-data updates. Cargo check will catch missing features, incompatible generated macros, and dependency version mismatches.
