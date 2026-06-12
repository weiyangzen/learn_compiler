# Research: sources/rust/compiler/rustc_type_ir_macros/src/lib.rs

## Purpose

`lib.rs` implements derive macros for `rustc_type_ir`: generic type visitation, type folding, lifting between interners, and a non-nightly customizable generic visitor. The generated impls remove repetitive boilerplate from type-ir data structures while respecting field attributes that skip or preserve fields.

## Important APIs and Data Structures

- `decl_derive!` exports `TypeVisitable_Generic`, `TypeFoldable_Generic`, `Lift_Generic`, and non-nightly `GenericTypeVisitable` derives.
- `has_ignore_attr(attrs, name, meta)` detects field attributes such as `#[type_visitable(ignore)]` and `#[type_foldable(identity)]`.
- `type_visitable_derive` emits `TypeVisitable<I>` impls that visit all non-ignored fields and short-circuit through `VisitorResult`.
- `type_foldable_derive` emits `TypeFoldable<I>` impls with both fallible and infallible folding; identity fields are retained unchanged.
- `lift_derive` emits `Lift<J>` impls and rewrites type paths from interner `I` to `J`.
- `lift(ty)` uses a `VisitMut` pass to replace leading `I` path segments with `J`.
- `customizable_type_visitable_derive` emits `GenericTypeVisitable<__V>` on non-nightly builds; nightly exports an empty proc macro because rustc-side behavior supplies the needed custom handling.

## Control Flow

Each derive validates that it is not applied to a union, ensures an `I` generic parameter exists when needed, adds `I: Interner` bounds, binds fields by move, then asks `synstructure` to construct match arms over variants. Visitor generation filters ignored fields before adding field bounds. Folder generation first builds code that either folds or preserves each field, then filters identity fields so they do not need `TypeFoldable`. Lifting collects per-field `Lift<J>` where-clauses, rewrites the self type with `I -> J`, and constructs each variant from lifted fields.

## Dependencies

The file depends on `quote`, `syn`, `syn::visit_mut::VisitMut`, and `synstructure`. Generated code depends on `rustc_type_ir::{Interner, TypeVisitable, TypeVisitor, TypeFoldable, FallibleTypeFolder, TypeFolder, VisitorResult, lift::Lift}`.

## Integration Points

Type definitions in `rustc_type_ir` use these derives heavily. Field attributes in files such as `ty_kind.rs` rely on this macro code to keep non-type fields out of visits/folds or to preserve compact flag fields. The macros are a build-time dependency for `rustc_type_ir`, so changes here affect large portions of the compiler type layer.

## Risks

Incorrect filtering can over-constrain ignored fields or accidentally traverse/fold identity fields. The `lift` path rewrite is syntactic and only rewrites leading `I` path segments; unusual type spellings may need manual impls. Generated short-circuit code must preserve `VisitorResult` residual semantics. Union derives intentionally panic. Nightly/non-nightly `GenericTypeVisitable` behavior must remain aligned with consumers.

## Test and Build Signals

Signals include compiling all crates that derive these macros, macro expansion tests if available, visitor/folder/lift behavior on structs/enums with ignored or identity fields, and feature-matrix builds for `nightly`. Any broad rustc_type_ir compile failure after changing data structures often points back to these generated bounds.
