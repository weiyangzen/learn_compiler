# Research: sources/rust/compiler/rustc_builtin_macros/src/deriving/default.rs

## Purpose
Generates builtin `Default` implementations for structs and enums, including support for enum `#[default]` variants and default field values when enabled.

## Important APIs/Data Structures
- `expand_deriving_default` creates a `TraitDef` for `Default::default`.
- `default_struct_substructure` constructs struct defaults.
- `default_enum_substructure`, `extract_default_variant`, and `validate_default_attribute` validate and construct enum defaults.
- `DetectNonVariantDefaultAttr` reports misplaced `#[default]` attributes.
- `has_a_default_variant` controls whether to skip adding `Default` as a generic bound.

## Control Flow
The expander first visits the item to reject non-variant `#[default]` uses. For structs, it generates unit/tuple/record construction using field default const blocks when present or `Default::default()` otherwise. For enums, it finds exactly one valid default variant, rejects non-unit variants unless default-field-values rules allow a nonempty struct variant with all defaults, rejects `#[non_exhaustive]`, validates that the default attribute is word-style and unique, then emits a `Self::Variant` path or struct literal.

## Dependencies
Uses generic derive framework, rustc AST visitors, `attr` helpers, `ControlFlow`, `SmallVec`, `ThinVec`, and local diagnostics.

## Integration Points
Called by builtin derive dispatch. It integrates with language attributes `#[default]`, `#[non_exhaustive]`, feature `default_field_values`, and generic derive bound generation.

## Risks
Attribute placement is subtle because the visitor intentionally walks variant contents but treats top-level variant attrs specially. Multiple-default suggestions depend on spans. Skipping `Default` as a bound when an enum has a default variant changes generic obligations and must remain intentional.

## Test/Build Signals
Tests should cover struct defaults, tuple/unit structs, enum default variants, no default variant suggestions, multiple default attributes, non-unit defaults with/without field defaults feature, non-exhaustive rejection, misplaced `#[default]`, and generic bound behavior.
