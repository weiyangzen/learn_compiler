# Research: sources/rust/tests/ui/traits/default_auto_traits/extern-types.rs
## Purpose
This Rust UI test exercises default auto trait bounds in `sources/rust/tests/ui/traits/default_auto_traits/extern-types.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `auto_traits`, `extern_types`, `lang_items`, `negative_impls`, `no_core`, `rustc_attrs`. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: implicit T: Leak here

## Important APIs/Data Structures
- Line 11: `trait PointeeSized`.
- Line 14: `trait MetaSized`.
- Line 17: `trait Sized`.
- Line 20: `trait Copy`.
- Line 23: `trait Leak`.
- Line 26: `fn foo`.
- Line 32: `type Opaque`.
- Line 35: `fn forward_extern_ty`.
- Line 36: `type leak`.
- Line 45: `type Opaque`.
- Line 49: `fn forward_extern_ty`.
- Line 51: `trait bound`.
- Line 55: `fn main`.
- Line 48: `impl !Leak for Opaque`.
- Line 26: associated or free item `foo`.
- Line 32: associated or free item `Opaque`.
- Line 35: associated or free item `forward_extern_ty`.
- Line 45: associated or free item `Opaque`.
- Line 49: associated or free item `forward_extern_ty`.
- Line 55: associated or free item `main`.
- Feature gates under test: `auto_traits`, `extern_types`, `lang_items`, `negative_impls`, `no_core`, `rustc_attrs`.

## Control Flow
- Execution or type checking enters `main` at line 55, where the fixture instantiates the relevant obligations.
- Default impl/item declarations create a specialization lattice for the compiler to compare.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- Compilation is expected to stop at annotated diagnostic points while still avoiding ICEs or unrelated secondary errors.

## Dependencies
- Imports `crate::*` into the test namespace.
- Declares module `extern_leak`, either inline or as a sibling fixture module.
- Declares module `extern_non_leak`, either inline or as a sibling fixture module.
- Revision directive `//@ revisions: current next` runs the same source under multiple configurations.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.
- Uses UI revisions to compare behavior across solver modes or feature configurations from the same source body.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- The test depends on unstable feature gates; feature renames, stabilization, or removal can invalidate both syntax and expected diagnostics.
- Because the file intentionally contains errors, changes in recovery can add or remove secondary diagnostics.

## Test/Build Signals
- Harness directive: `//@  compile-flags:  -Zexperimental-default-bounds`.
- Harness directive: `//@ revisions: current next`.
- Harness directive: `//@ [next] compile-flags: -Znext-solver`.
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 1 total.
- Diagnostic sample: `Line 51: : the trait bound `extern_non_leak::Opaque: Leak` is not satisfied`.
