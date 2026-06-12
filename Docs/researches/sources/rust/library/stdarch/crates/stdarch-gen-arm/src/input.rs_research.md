# Research: sources/rust/library/stdarch/crates/stdarch-gen-arm/src/input.rs

## Purpose

`input.rs` models the variant input space for an intrinsic specification. It deserializes type sets, predication methods, and scalar `_n` operands, then produces concrete `InputSet` combinations that drive wildcard resolution and per-variant intrinsic generation.

## Important APIs/Data Structures

- `InputType` represents one variant dimension item: `PredicateForm`, `NVariantOp`, or `Type(TypeKind)`.
- `InputSet` wraps a list of `InputType` values and offers iteration, sorting, type counting, and indexed type lookup.
- `InputSetEntry` wraps one or more `InputSet` alternatives within the `types` matrix.
- The `many_or_one` serde helper accepts either one value or a list, keeping YAML compact.
- `validate_types()` ensures all product-list rows in `types` have compatible lengths.
- `IntrinsicInput` contains `types`, flattened `PredicationMethods`, and `n_variant_op`.
- `GeneratorInput` is the top-level YAML shape: flattened `GlobalContext` plus `intrinsics`.

## Control Flow

`IntrinsicInput::variants()` builds a top-level cartesian product. If `types` are present, it expands each row and nested product list into concrete type combinations. If the intrinsic name contains a predication mask, it compiles predicate forms from `PredicationMethods` and adds them as another product dimension. If `n_variant_op` is present, it adds two alternatives: no `_n` operand and the selected operand. The final iterator flattens each product into one `InputSet`, skipping empty combinations.

`InputSet::typekind()` controls how type wildcards are resolved. Unindexed `{type}` only resolves when there is exactly one type, while indexed lookups require multi-type input shape. This protects specs from accidentally using ambiguous type placeholders.

## Dependencies

The file depends on `GlobalContext`, `Intrinsic`, `PredicateForm`, `PredicationMask`, `PredicationMethods`, `TypeKind`, `WildString`, `serde`, and `itertools` cartesian-product helpers.

## Integration Points

`Intrinsic::generate_variants()` calls `IntrinsicInput::variants()` for every spec entry. `LocalContext` stores each resulting `InputSet`, and wildcard providers in `context.rs` resolve types, predicate forms, and `_n` operands from it. The SVE2 YAML spec uses this machinery heavily through type matrices, `{_mxz}` naming masks, `zeroing_method`, and `n_variant_op`.

## Risks

The cartesian-product behavior can generate many variants from compact YAML, so malformed type matrices have a broad blast radius. The indexed/unindexed type lookup rules are strict and can surprise spec authors when moving from one type to multiple type columns. `validate_types()` checks only row product-list lengths, not semantic compatibility between argument templates and type positions.

## Test/Build Signals

This file includes unit tests for empty inputs, cartesian type products, `_n` variants, invalid type-list lengths, invalid predication masks, invalid predication requests, and zeroing predication. Stronger integration signals are successful full-spec variant generation and stable ordering from `Ord` implementations before token emission.
