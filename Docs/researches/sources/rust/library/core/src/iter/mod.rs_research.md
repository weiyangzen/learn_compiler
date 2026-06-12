# Research: sources/rust/library/core/src/iter/mod.rs

## Purpose
Defines the public `core::iter` module surface: documentation, shared macros, re-exports of iterator traits, source constructors, range support, and adapter types/functions.

## Important APIs/data structures
- Module documentation explains iterator organization, `Iterator`, `IntoIterator`, adapters, laziness, infinite iterators, and implementation guidance.
- `impl_fold_via_try_fold!` macro derives fold-style methods from try-fold-style methods using `NeverShortCircuit`.
- Re-exports adapter types/functions such as `Map`, `Filter`, `Zip`, `Flatten`, `StepBy`, `MapWindows`, `zip`, and `chain`.
- Re-exports source iterators/functions such as `empty`, `once`, `repeat`, `repeat_n`, `from_fn`, and `successors`.
- Re-exports traits including `Iterator`, `IntoIterator`, `DoubleEndedIterator`, `ExactSizeIterator`, `FusedIterator`, `TrustedLen`, `InPlaceIterable`, `FromIterator`, `Extend`, `Sum`, and `Product`.

## Control flow
- This file mostly wires modules and exports rather than performing runtime iteration.
- The macro expands inside child adapter implementations to implement `fold`, `rfold`, `spec_fold`, or `spec_rfold` through their try-fold counterparts.
- Submodules `adapters`, `range`, `sources`, and `traits` are declared after the re-export block.

## Dependencies
- Depends on child modules `adapters`, `range`, `sources`, and `traits`.
- Uses `crate::ops::NeverShortCircuit` inside the macro expansion.

## Integration points
- This is the main import path for users of `core::iter` and `std::iter`.
- Child adapter files rely on `impl_fold_via_try_fold!` being defined before modules are loaded.
- Stability attributes here define which iterator APIs are stable, unstable, or crate-internal.

## Risks
- Re-export mistakes can be public API regressions even when implementation files are correct.
- Macro changes affect many adapters' fold behavior and short-circuit equivalence.
- Documentation must stay aligned with iterator semantics, especially non-fused iterators and panic states.

## Test/build signals
- Rustdoc/doctests cover many examples in the module documentation.
- Build signals include public API stability checks, feature-gate validation, and child-module compilation.
