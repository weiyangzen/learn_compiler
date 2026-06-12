# Research: sources/rust/src/tools/clippy/clippy_lints/src/inconsistent_struct_constructor.rs

## Purpose
This file implements `INCONSISTENT_STRUCT_CONSTRUCTOR`, warning when struct literal fields are initialized in an order different from the struct definition.

## Important APIs/Data Structures
`InconsistentStructConstructor` stores `check_inconsistent_struct_field_initializers`. `is_consistent_order` compares constructor field names against a definition-order map. `suggestion` rebuilds field snippets sorted by definition order while preserving separators. `field_with_attrs_span` extends a field span to include attached attributes.

## Control Flow
`check_expr` matches struct literals, computes suggestion applicability based on shorthand-only fields or config, skips expanded code, resolves the expression type to a local struct ADT, builds a field-name-to-index map from the variant, and returns if field order is already consistent. It respects lint allow/expect state on the struct definition before emitting a sorted-field suggestion.

## Dependencies
The module depends on HIR struct expression fields, rustc ADT metadata, type checking, source snippets, `fulfill_or_allowed`, and Clippy configuration.

## Integration Points
This standalone late lint reads `Conf::check_inconsistent_struct_field_initializers`. It lets users opt into maybe-incorrect suggestions for non-shorthand fields where evaluation order could matter.

## Risks
Reordering non-shorthand initializers can change evaluation order, so those suggestions are gated and marked `MaybeIncorrect`. The lint only handles local struct ADTs and not external definitions. Attribute-aware spans must stay correct for field-level attributes.

## Test/Build Signals
Tests should cover shorthand fields, non-shorthand fields with config on/off, field attributes, already ordered fields, local versus external structs, macro expansions, lint allowances on type definitions, and evaluation-order-sensitive expressions.
