# Research: sources/rust-clippy/clippy_lints/src/inconsistent_struct_constructor.rs

## Purpose
`inconsistent_struct_constructor.rs` implements the `INCONSISTENT_STRUCT_CONSTRUCTOR` pedantic lint. It reports struct literals whose field initializer order differs from the field order in the struct definition, improving readability without changing runtime semantics.

## Important APIs/data structures
`InconsistentStructConstructor` stores `check_inconsistent_struct_field_initializers`, which controls whether non-shorthand initializers are suggested. A `FxHashMap<Symbol, usize>` maps field names to definition order. Helper functions are `is_consistent_order`, `suggestion`, and `field_with_attrs_span`.

## Control flow
`check_expr` only processes `ExprKind::Struct`. It classifies all-shorthand literals as machine-applicable and, if configured, non-shorthand literals as maybe incorrect. The lint skips macro expansions, resolves the expression type to a local struct ADT, builds the definition order map from the variant fields, and returns if the literal order is already monotonic. Otherwise it emits a diagnostic over the field span and builds a reordered source suggestion preserving inter-field whitespace and field attributes.

## Dependencies
The lint depends on HIR struct literal data, type checking results, ADT metadata, `fulfill_or_allowed`, source snippets, and rustc applicability levels.

## Integration points
`lib.rs` registers it as a late pass using `InconsistentStructConstructor::new(conf)`. It cooperates with lint attributes on the struct type by checking `fulfill_or_allowed` against the type HIR id.

## Risks
Reordering non-shorthand fields can change evaluation order, so that mode is gated and marked `MaybeIncorrect`. Field snippets with complex attributes or comments rely on source span accuracy. Local-only ADT filtering means external structs are not linted.

## Test/build signals
Expected tests cover shorthand reorder suggestions, non-shorthand config behavior, attributes on fields, macro exclusions, local struct filtering, and side-effect-sensitive applicability. Build signals include changes to `ExprKind::Struct`, ADT variant APIs, or `ExprField` span handling.
