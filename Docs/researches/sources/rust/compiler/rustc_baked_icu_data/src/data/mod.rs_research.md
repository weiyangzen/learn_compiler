# Research: sources/rust/compiler/rustc_baked_icu_data/src/data/mod.rs

## Purpose
This generated module wires baked ICU4X list-formatting data into provider macros. It is included by `lib.rs` and supplies the macro used to implement data provider traits for `BakedDataProvider`.

## Important APIs/Data Structures
- `include!("list_and_v1.rs.data")` pulls in generated data and implementation macros.
- `__make_provider!` defines provider marker setup and a hidden exported macro.
- `make_provider` re-exports `__make_provider`.
- `impl_data_provider!` calls `make_provider!` and `impl_list_and_v1!` for a provider type.

## Control Flow
At compile time, the included generated data defines `impl_list_and_v1!`. `lib.rs` invokes `impl_data_provider!(BakedDataProvider)` inside a const block, which expands to provider marker implementation and list data provider implementations.

## Dependencies
The generated macros require `icu_list`, `icu_locale/compiled_data`, `icu_provider`, `icu_provider/baked`, and `zerovec`. The marker macro uses `icu_provider::marker::impl_data_provider_never_marker`.

## Integration Points
This module is included rather than imported as a normal module, so its macros are available in `lib.rs` immediately after `include!("data/mod.rs")`. It is the bridge between generated baked data and the manual public provider API.

## Risks
The file is generated; manual edits are likely to be overwritten. Macro names and required crate features are tied to the ICU4X datagen version. The `clippy::msrv = "1.86"` attribute in the generated marker may need review when compiler MSRV policies change.

## Test/Build Signals
Successful compilation confirms that the generated `list_and_v1.rs.data` file, dependency features, and provider macro expansion are compatible. Regeneration should be followed by a crate build.
