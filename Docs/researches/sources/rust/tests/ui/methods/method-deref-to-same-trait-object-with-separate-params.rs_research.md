# Research: sources/rust/tests/ui/methods/method-deref-to-same-trait-object-with-separate-params.rs

## Purpose
- This test covers trait-driven method resolution with bounds, projections, object receivers, or alias-like self types.
- Source comments emphasize: This tests a few edge-cases around `arbitrary_self_types`. Most specifically, it checks that the `ObjectCandidate` you get from method matching can't match a trait with the same DefId as a supertrait but a bad type parameter.
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `deref`, `foo`, `objectcandidate_impl`, `traitcandidate_impl`, `traitcandidate_impl_with_nuisance`, `neither_impl`, `both_impls`, `both_impls_with_nuisance`, `main`.
- Structs: `Smaht`.
- Traits: `with`, `Foo`, `X`, `Marker`, `FinalFoo`, `NuisanceFoo`.
- Type aliases: `parameter`, `Target`, `of`.
- Impl blocks under test: `impl Deref for Smaht<T, MISC>`, `impl X<u32> for ()`, `impl Marker for dyn Foo`, `impl X<u64> for T`, `impl Deref for dyn Foo`, `impl Foo for ()`, `impl FinalFoo for ()`, `impl NuisanceFoo for T`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Loops are used to keep values live, produce divergent bodies, or force repeated MIR/dataflow states.
- Pattern matching drives variant discrimination, method-path parsing, or dataflow over branch-sensitive places.
- The central control path is method candidate probing: receiver adjustment, trait/inherent candidate collection, obligation evaluation, and final call or diagnostic selection.

## Dependencies
- Imports include `std::marker::PhantomData`, `std::ops::{CoerceUnsized, Deref, DispatchFromDyn}`, `std::marker::{PhantomData, Unsize}`, `internal::X`, `nuisance_foo::NuisanceFoo`.
- Unstable features enabled: `arbitrary_self_types, coerce_unsized, dispatch_from_...`, `unsized_fn_params`.
- Standard/core library touchpoints include `std::marker`, `Box`.

## Integration Points
- Integrates with the UI test suite for type checking, method probe diagnostics, receiver adjustment, and trait-selection behavior.

## Risks
- Method lookup is order-sensitive; changes to autoderef/autoref, trait candidate filtering, or fallback inference can alter both accepted calls and diagnostic wording.

## Test/Build Signals
- Compiletest directives present in the file define its harness mode: `//@ dont-require-annotations: NOTE`.
- Inline annotations expect diagnostics including `ERROR mismatched types`, `NOTE expected `()`, found `u32``, `NOTE expected `()`, found `u64``, `ERROR multiple applicable items in scope`, `NOTE expected `()`, found `u8``.
