# Research: sources/rust/compiler/rustc_builtin_macros/src/deriving/generic/mod.rs

## Purpose
Provides the shared code-generation engine for most builtin derives. It abstracts impl creation, generic bounds, method signatures, field access, enum matching, discriminant handling, packed-struct safety, and callback-based method body construction.

## Important APIs/Data Structures
- `TraitDef` describes the trait impl to generate: path, bounds, supported targets, methods, associated types, constness, safety, and rustdoc visibility.
- `MethodDef` describes one generated method and holds a `combine_substructure` callback.
- `Substructure`, `FieldInfo`, `StaticFields`, and `SubstructureFields` describe the target data layout passed to derive-specific callbacks.
- `BlockOrExpr` stores generated statements plus optional expression until a block or expression is needed.
- `FieldlessVariantsStrategy` controls enum fieldless-variant treatment.
- `CsFold` and `cs_fold` support reusable field folding for comparison-like derives.

## Control Flow
`TraitDef::expand_ext` validates the annotatable and dispatches to struct, enum, or union expansion. It creates method bodies through `MethodDef` helpers, then `create_derived_impl` builds the final impl item with generic parameters, where clauses, additional trait bounds, optional `Copy` bounds for packed structs, associated types, const-impl attributes, and `#[automatically_derived]`. Struct methods either access fields directly or summarize static fields. Enum methods generate discriminant lets, variant match arms, special fieldless handling, and default/unreachable arms as needed before invoking the derive-specific callback.

## Dependencies
Depends on rustc AST builders, attribute parsing for `repr(packed)`, HIR attribute kinds, span symbols, `thin_vec`, `RefCell`, and local `deriving` helpers and diagnostics.

## Integration Points
All major derive files construct `TraitDef`/`MethodDef` values and receive `Substructure` callbacks from this module. It is the central integration point between derive-specific semantics and rustc AST construction.

## Risks
Generic bound inference is the highest-risk area, especially associated type paths, bound generic params, packed structs requiring `Copy`, and preserving user where clauses. Enum matching must avoid quadratic code while preserving semantics. Span hygiene is pervasive: field privacy, generated paths, and lint attributes depend on correct contexts. New AST forms or representation attributes may require updates.

## Test/Build Signals
Broad derive UI and codegen tests are the main signals: generic bounds, associated types in fields, higher-ranked bounds, packed structs, empty enums, fieldless enums, enum discriminants, const derives, rustdoc visibility, lint attribute propagation, and all builtin derive behavior that depends on this engine.
