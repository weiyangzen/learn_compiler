# Research: sources/rust/compiler/rustc_hir/src/hir/tests.rs

## Purpose

This file contains focused unit tests for representation compatibility inside `hir.rs`. It verifies that selected `TyKind` and `ConstArgKind` variants can round-trip between unambiguous (`Unambig = ()`) and ambiguous (`Unambig = AmbigArg`) forms without corrupting layout or payloads. It also checks that `TyKind::TraitObject` preserves the `TraitObjectSyntax` tag stored in a `TaggedRef` across those conversions.

The tests exist because production APIs in `hir.rs` use unsafe pointer casts to reinterpret the same HIR data under different zero-sized marker parameters. These tests are a direct guard for those layout assumptions.

## Important APIs/Data Structures

- `define_tests!` is a local macro that generates tests for enum variants. Each generated test constructs an unambiguous variant, transmutes it to the ambiguous instantiation, checks it matches the expected variant shape, transmutes it back, and checks the original shape again.
- Generated tests cover `TyKind::Never`, `TyKind::Tup`, `TyKind::Ptr`, `TyKind::Array`, and `ConstArgKind::Anon`.
- Test fixtures use `Ty`, `ConstArg`, `AnonConst`, `BodyId`, `HirId::INVALID`, `DUMMY_SP`, `LocalDefId`, `DefIndex::ZERO`, and `MutTy` to construct minimal valid HIR values.
- `trait_object_roundtrips` calls `trait_object_roundtrips_impl` for both `TraitObjectSyntax::Dyn` and `TraitObjectSyntax::None`.
- `trait_object_roundtrips_impl` builds a `Lifetime`, wraps it in `TaggedRef::new(&lt, syntax)`, embeds it in `TyKind::TraitObject`, and asserts that the tag survives both transmute directions.

## Control Flow

The macro-generated tests follow the same control flow:

1. Construct an unambiguous enum variant using the provided initializer tokens.
2. Unsafely transmute the value into the same enum with `AmbigArg`.
3. Assert with `matches!` that the ambiguous value has the expected variant and payload form.
4. Unsafely transmute back to the unambiguous enum.
5. Assert the final value again matches the expected original shape.

The trait object test is separate because it must inspect pointer-tag metadata rather than only matching a plain variant payload. It constructs a tagged lifetime reference, transmutes to ambiguous form, matches `TyKind::TraitObject`, checks `tagged_ref.tag() == syntax`, transmutes back, and repeats the tag check.

## Dependencies

The file is a child test module of `hir.rs` via `#[cfg(test)] mod tests;`, so it imports all parent definitions with `use super::*`. It also imports `rustc_span::def_id::DefIndex` to construct a dummy `LocalDefId`.

It relies on standard-library `std::mem::transmute` in test code, and on HIR definitions from the parent file including `TyKind`, `ConstArgKind`, `AmbigArg`, `TaggedRef`, `TraitObjectSyntax`, `Lifetime`, `LifetimeKind`, `LifetimeSource`, and `LifetimeSyntax`.

## Integration Points

These tests directly validate the unsafe conversion contracts used by `Ty::as_unambig_ty`, `Ty::try_as_ambig_ty`, `ConstArg::as_unambig_ct`, and `ConstArg::try_as_ambig_ct` in `hir.rs`. The covered enum variants are representative layout sentinels for normal payloads, nested HIR references, arrays containing const args, and anonymous consts.

The trait object test integrates with the `TaggedRef<'hir, Lifetime, TraitObjectSyntax>` representation in `TyKind::TraitObject`, ensuring that the marker-parameter transmute does not disturb pointer-tag state.

## Risks

- The test macro uses `unsafe transmute`, so the tests must remain narrowly scoped to layout validation. Adding cases that are not actually layout-compatible could create undefined behavior in tests.
- The coverage is representative rather than exhaustive. New variants added to `TyKind` or `ConstArgKind` may still need explicit tests if they introduce new layout concerns.
- These tests assume the parent enum `repr` attributes and zero-sized marker parameter behavior remain as defined in `hir.rs`. Removing `repr(C)` or `repr(u8)` from the production types may make these tests fail or become invalid.
- `TraitObject` is special because of pointer tagging; changes to `Lifetime` alignment or `TaggedRef` usage can break this test even if ordinary enum variant round-trips still pass.

## Test/Build Signals

- The generated unit tests should pass under the `rustc_hir` crate test target.
- Failures indicate a serious compatibility issue in the unsafe ambiguous/unambiguous HIR representation rather than a normal semantic regression.
- These tests complement, but do not replace, the 64-bit static size assertions in `hir.rs`.
- A compiler build that compiles `hir.rs`, `intravisit.rs`, and this test module is a useful signal that both the representation and the visitor-facing APIs still agree.
