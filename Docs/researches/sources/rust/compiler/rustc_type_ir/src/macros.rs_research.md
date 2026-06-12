# Research: sources/rust/compiler/rustc_type_ir/src/macros.rs

## Purpose

`macros.rs` defines a helper macro for trivial traversal implementations on copy-like values that do not contain arena-allocated type IR. It reduces boilerplate for types that should be unchanged by folding and invisible to type visiting.

## Important APIs/Data Structures

- `TrivialTypeTraversalImpls!` implements `TypeFoldable<I>` and `TypeVisitable<I>` for each supplied type.
- The macro is invoked for unit, booleans, integer scalars, variance/direction enums, universe and De Bruijn indices, solver marker enums, and `Mutability`.

## Control Flow

Generated `try_fold_with` returns `Ok(self)`, `fold_with` returns `self`, and `visit_with` returns the visitor's output result without invoking visitor hooks.

## Dependencies

The macro depends on `$crate::Interner`, `$crate::TypeFoldable`, `$crate::FallibleTypeFolder`, `$crate::TypeFolder`, `$crate::TypeVisitable`, `$crate::TypeVisitor`, and `$crate::VisitorResult`.

## Integration Points

The generated impls make scalar fields compatible with derived fold/visit implementations throughout the type IR. This supports structures in predicates, binders, solver goals, and flags that include scalar markers alongside actual type data.

## Risks

Only truly atomic values belong in this list. Adding a type that contains interner-owned or arena-backed data would cause folders and visitors to skip it. Removing a type may break derive-generated traversal implementations that require all fields to implement traversal traits.

## Test/Build Signals

Compile-time derive failures are the main signal. Behavioral coverage comes from folding/visiting structures that include these scalar fields and confirming traversal ignores only the intended data.
