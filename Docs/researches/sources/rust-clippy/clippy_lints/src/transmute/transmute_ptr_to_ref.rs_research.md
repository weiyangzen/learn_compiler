# Research: sources/rust-clippy/clippy_lints/src/transmute/transmute_ptr_to_ref.rs

## Purpose
Implements the helper for `TRANSMUTE_PTR_TO_REF`. It detects transmutes from raw pointers to references and suggests explicit dereference/cast forms like `&*ptr` or `&mut *ptr.cast::<T>()`.

## Important APIs/Data Structures
The exported `check` receives source/destination types, an argument `Sugg`, the transmute path, and `Msrv`. `get_explicit_type` extracts the destination pointee type from explicit `transmute::<From, &To>` generic arguments when available.

## Control Flow
`check` matches `(RawPtr(from_pointee), Ref(_, to_pointee, mutability))`. It emits the lint and constructs a suggestion based on reference mutability, explicit generic destination type, target sizedness, erased regions, and pointer-cast MSRV. It chooses between `.cast::<T>()`, direct pointer casts, intermediate `*const/*mut ()` casts, or a simple `&*arg` when the pointee types already match.

## Dependencies
The helper depends on rustc type kinds, HIR generic arguments and type syntax, sizedness checks, erased-region detection, source snippets, MSRV `POINTER_CAST`, and `Sugg` unary/cast builders.

## Integration Points
It is dispatched from `transmute/mod.rs` after field extraction, so a single-field wrapper around a pointer can be treated as the pointer expression for suggestions.

## Risks
Raw-pointer-to-reference conversion has aliasing, validity, alignment, and lifetime safety requirements that the lint cannot prove. Suggestions are careful about unsized pointees and erased regions but may still be `MaybeIncorrect` in metadata-heavy cases.

## Test/Build Signals
No inline tests are present. UI tests should cover const and mut references, explicit and inferred destination types, sized and unsized pointees, erased-region cases, MSRV variants, and matching vs differing pointee types.
