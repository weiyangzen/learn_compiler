# Research: sources/rust/src/tools/rustfmt/config_proc_macro/src/item_enum.rs

## Purpose
This module generates the full implementation for `#[config_type]` applied to enums, including the rewritten enum definition and trait implementations used by rustfmt configuration.

## Important APIs/Data Structures
The entrypoint is `define_config_type_on_enum`. Helper generators include `impl_doc_hint`, `impl_display`, `impl_from_str`, `impl_serde`, and `impl_deserialize`. `process_variant` strips macro-only attributes. `fields_in_variant` creates match patterns for unit, tuple, and struct variants.

## Control Flow
Expansion wraps the enum in a hidden module named from the enum identifier, derives common traits, emits cleaned variants, adds generated impls, and re-exports the enum with the original visibility. Unit variants get `Display`, `FromStr`, and deserialization support; all variants participate in doc-hint and serde generation, though non-unit display branches fall through to `unimplemented!`.

## Dependencies
The module depends on `quote`, `quote_spanned`, `syn`, and helpers from `attrs` and `utils`. Generated code depends on `crate::config::ConfigType`, `std::fmt`, `std::str::FromStr`, and serde traits.

## Integration Points
It is called by `config_type.rs` and ultimately by the proc-macro attribute in `lib.rs`. The generated `ConfigType` impl drives rustfmt config documentation and stable variant checks.

## Risks
There is a likely typo in the named-field serde pattern (`#ident::v_ident{..}`) that appears to omit interpolation for `v_ident`. Non-unit variants have limited support and may serialize but not display/deserialize as expected.

## Test/Build Signals
The smoke test validates basic enum expansion. Stronger signals would compile enums with custom values, unstable variants, tuple variants, named variants, serde round trips, and invalid strings.
