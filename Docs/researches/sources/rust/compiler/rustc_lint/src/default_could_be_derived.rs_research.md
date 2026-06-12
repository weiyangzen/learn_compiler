# Research: sources/rust/compiler/rustc_lint/src/default_could_be_derived.rs

## Purpose

`default_could_be_derived.rs` implements `default_overrides_default_fields`, a feature-gated lint for the `default_field_values` feature. It detects manual `Default` implementations that explicitly override fields already carrying default field values.

## Important APIs/Data Structures

The lint pass is `DefaultCouldBeDerived`. `WrongDefaultImpl` is a custom diagnostic decorator carrying the type definition id, original field map, fields used by the struct literal, and impl span. It uses `FxHashMap<Symbol, &hir::FieldDef>` to map declared struct fields by name.

## Control Flow

`check_impl_item` filters to trait impl items for the diagnostic `default_fn`, skips automatically derived impls, resolves the impl self type to an ADT, and retrieves the local struct field definitions. It only handles `fn default()` bodies that are a block with a single struct literal expression and no base expression. If any field explicitly supplied in that literal has a declared default value, it emits the lint over the impl. The diagnostic labels each overridden default field; if all provided fields are defaulted, it suggests adding `#[derive(Default)]` and removing the impl.

## Dependencies

The pass depends on HIR impl item metadata, type queries from `TyCtxt`, diagnostic item lookup for `sym::default_fn`, default field metadata on `hir::FieldDef`, and typed diagnostic construction with `rustc_errors::Diagnostic`.

## Integration Points

The lint integrates with the default-field-values feature gate and with derive detection via `tcx.is_automatically_derived`. It emits through `LateContext`/`TyCtxt` and uses source spans from the struct definition and impl body to build suggestions.

## Risks

The implementation is intentionally narrow. It ignores default bodies with statements, non-struct-literal returns, base update syntax, non-local type definitions, and potential cases where fields could be promoted to default field values. Suggestion correctness depends on all provided fields being removable when deriving `Default`.

## Test/Build Signals

Tests should cover manual defaults that override defaulted fields, manual defaults using only mandatory fields with `..`, derived defaults that should be ignored, mixed default and non-default fields, tuple/unit structs, non-local types, and feature-gate behavior.
