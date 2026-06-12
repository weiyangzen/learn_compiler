# Research: sources/rust/tests/ui/feature-gates/feature-gate-custom_attribute2.rs

## Purpose
This UI test verifies that the `custom_attribute2` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
structs: StLt, StTy; enums: EnLt, EnTy; traits: TrLt, TrTy; impls: StLt<'e>, StTy<M>, TrLt<'f> for StLt<'f>, TrTy<N> for StTy<N>, StTy<I>; functions: foo, f_lt, f_ty, m_lt, m_ty, hof_lt, and 1 more; types: TyLt, TyTy

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-custom_attribute2.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-custom_attribute2.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (17 diagnostic marker(s))

Representative diagnostic markers: //~^ ERROR cannot find attribute `lt_struct` in this scope; //~^ ERROR cannot find attribute `ty_struct` in this scope; //~^ ERROR cannot find attribute `lt_enum` in this scope; //~^ ERROR cannot find attribute `ty_enum` in this scope; //~^ ERROR cannot find attribute `lt_trait` in this scope; //~^ ERROR cannot find attribute `ty_trait` in this scope; plus 11 more
