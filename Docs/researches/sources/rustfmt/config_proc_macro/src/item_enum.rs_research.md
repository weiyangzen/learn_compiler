# Research: sources/rustfmt/config_proc_macro/src/item_enum.rs

## Purpose
Generates the enum definition and trait implementations for `#[config_type]` enum inputs.

## Important APIs/data structures
Main API is `define_config_type_on_enum`. Generated code includes a private module, re-exported enum, derives, `ConfigType`, `Display`, `FromStr`, `serde::Serialize`, and `serde::Deserialize` implementations. Internal helpers process variants and generate match arms.

## Control flow
The macro wraps the enum in a generated module, filters macro-specific attributes from variants, computes doc hints and config values, then emits implementations. Unit variants are supported for display/from-str/deserialization; serde serialization attempts to cover all variants.

## Dependencies
Depends on `proc_macro2`, `quote`, `syn`, local `attrs` helpers, and `utils::fold_quote`/`is_unit`. Generated code expects `crate::config::ConfigType` and `serde` to be available at expansion sites.

## Integration points
Used by `config_type.rs` and ultimately by rustfmt configuration types. Attribute values influence user-facing config documentation, parsing, and serialization.

## Risks
Non-unit variants are not fully supported by all generated impls. The named-field serde pattern appears suspicious (`#ident::v_ident{..}` instead of using the variant identifier), which may fail for named variants. The generated module/re-export pattern may affect visibility and paths.

## Test/build signals
`tests/smoke.rs` includes an enum with unit and tuple variants, giving compile-time coverage of macro expansion. Broader serde/display/from-str behavior depends on downstream rustfmt config tests.
