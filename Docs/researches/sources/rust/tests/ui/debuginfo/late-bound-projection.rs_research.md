# Research: sources/rust/tests/ui/debuginfo/late-bound-projection.rs

## Purpose
This build-pass test fixes coverage for issue 94998, ensuring debuginfo generation handles a late-bound lifetime projected through a trait-object return type.

## Important APIs/Data Structures
It defines an empty `Trait` and public function `run(_: &dyn FnOnce(&()) -> Box<dyn Trait + '_>)`.

## Control Flow
There is no executable body beyond accepting a function trait object. Compilation of the signature is the test.

## Dependencies
The test depends on `FnOnce`, boxed trait objects, elided placeholder lifetime `'_`, and `-Cdebuginfo=2`.

## Integration Points
It exercises HIR/type lowering, late-bound lifetime handling, projection into trait-object bounds, and debuginfo type emission for an `rlib`.

## Risks
The test is only meaningful with debuginfo enabled. Simplifying the signature to remove `'_` or `FnOnce` would lose coverage.

## Test/Build Signals
Expected signal is successful `rlib` compilation with debuginfo.
