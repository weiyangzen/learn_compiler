# Research: sources/rust/compiler/rustc_mir_transform/src/elaborate_box_derefs.rs

## Purpose

`elaborate_box_derefs.rs` rewrites dereferences of `Box<T>` into dereferences of the raw pointer stored inside `Box`'s internal `Unique`/`NonNull` fields. This is required because `Box` itself is not a pointer in MIR.

## Important APIs and Data Structures

- `build_ptr_tys(tcx, pointee, unique_def, nonnull_def)` constructs `Unique<T>`, `NonNull<T>`, and `*const T` types.
- `build_projection(unique_ty, nonnull_ty)` returns the two field projections to reach the boxed pointer.
- `ElaborateBoxDerefVisitor` mutates places and inserts pointer temps.
- `ElaborateBoxDerefs` implements the required MIR pass.

## Control Flow

The pass first finds the `owned_box` lang item, then discovers the internal `Unique` and `NonNull` ADT definitions from field types, ICEing with span bugs if the expected structure is absent. The visitor assumes prior deref separation: if a place starts with `Deref` and its base local type is `Box<T>`, it creates a pointer temp, inserts a transmute from the nested field projection to that pointer type at the current location, and changes the place local to the temp. After applying the patch, it separately rewrites var debug info projections to describe the equivalent path through `Unique`, `NonNull`, a `NotNull` pattern field, and the final deref.

## Dependencies

The file depends on MIR mut visitors, `MirPatch`, `FieldIdx`, `TyCtxt`, ADT/type APIs, `PatternKind::NotNull`, `span_bug`, and the lang item layout of `Box`, `Unique`, and `NonNull`.

## Integration Points

`deref_separator.rs` must run before this so box derefs are first projections. Drop elaboration has related box-specific pointer projection logic for dropping box contents. Debug info rewriting keeps user-facing debug places meaningful after operational MIR places are rewritten.

## Risks

The pass relies on the exact internal field layout of `Box -> Unique -> NonNull`. Transmute-based pointer extraction must match representation expectations. If deref separation invariants fail, non-leading box derefs may not be rewritten. Debug projection rewriting uses pattern types and is allowed only for debug info; applying that shape to executable MIR would be invalid.

## Test and Build Signals

Tests should cover simple and projected `Box<T>` derefs, debug info for boxed values, absence of the box lang item, and internal layout assumptions. MIR after the pass should no longer directly dereference a `Box` local; it should dereference a pointer temp instead.
