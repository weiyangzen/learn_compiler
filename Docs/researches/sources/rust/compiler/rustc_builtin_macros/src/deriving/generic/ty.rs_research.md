# Research: sources/rust/compiler/rustc_builtin_macros/src/deriving/generic/ty.rs

## Purpose
Defines a compact type/path representation used by the generic derive engine to describe trait paths, method argument types, return types, and generated generic bounds.

## Important APIs/Data Structures
- `Path` represents local or standard-library paths with type parameters.
- `PathKind::{Local, Std}` controls whether `$crate` is inserted.
- `Ty::{Self_, Ref, Path, Unit, AstTy}` models the subset of types needed by derive generators.
- `Bounds` stores method generic parameter bounds.
- `self_ref` and `get_explicit_self` are convenience helpers for `&Self` and method receivers.

## Control Flow
`Path::to_path` converts symbolic paths and type parameters into AST paths, inserting `$crate` for standard paths. `Ty::to_ty` converts compact types into AST types; `Ty::to_path` handles path-only contexts and bugs on invalid forms such as references. `Bounds::to_generics` converts symbolic generic bounds into rustc `Generics` for generated methods.

## Dependencies
Uses rustc AST type/path/generic APIs, `ExtCtxt`, `Ident`, `Symbol`, `kw::DollarCrate`, `DUMMY_SP`, and `ThinVec`.

## Integration Points
Imported by every builtin derive implementation to specify trait paths, return types, argument types, and additional bounds without writing raw AST construction repeatedly.

## Risks
`Std` path generation relies on `$crate` insertion and def-site context; mistakes affect hygiene and no-std/core resolution. `AstTy` can only be converted to a path when the underlying AST type is path-shaped. Lifetimes are intentionally not represented in `Path` parameters here, so uses must stay within supported derive needs.

## Test/Build Signals
Signals come from all builtin derive tests involving generated paths, generic parameters, method generics, references, `Self` paths, unit returns, and no-std/core path hygiene.
