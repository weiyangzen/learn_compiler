# Research: sources/rust/tests/ui/traits/const-traits/trait-default-body-stability.rs
## Purpose
This Rust UI test exercises const trait semantics in `sources/rust/tests/ui/traits/const-traits/trait-default-body-stability.rs`. Its expected harness mode is check-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `staged_api`, `const_trait_impl`, `const_t_try`, `const_try`, `const_try_residual`, `try_trait_v2`. An in-file comment frames the scenario as: Should be allowed.

## Important APIs/Data Structures
- Line 16: `struct T`.
- Line 20: `const Try`.
- Line 21: `type Output`.
- Line 22: `type Residual`.
- Line 24: `fn from_output`.
- Line 28: `fn branch`.
- Line 35: `const Residual`.
- Line 36: `type TryType`.
- Line 41: `const FromResidual`.
- Line 42: `fn from_residual`.
- Line 49: `const trait`.
- Line 51: `fn bar`.
- Line 54: `trait fn`.
- Line 54: `const contexts`.
- Line 58: `fn main`.
- Line 20: `impl const Try for T`.
- Line 35: `impl const Residual<T> for T`.
- Line 41: `impl const FromResidual for T`.
- Line 21: associated or free item `Output`.
- Line 22: associated or free item `Residual`.
- Line 24: associated or free item `from_output`.
- Line 28: associated or free item `branch`.
- Line 36: associated or free item `TryType`.
- Line 42: associated or free item `from_residual`.
- Line 51: associated or free item `bar`.
- Line 58: associated or free item `main`.
- Feature gates under test: `staged_api`, `const_trait_impl`, `const_t_try`, `const_try`, `const_try_residual`, `try_trait_v2`, `try_trait_v2_residual`.

## Control Flow
- Execution or type checking enters `main` at line 58, where the fixture instantiates the relevant obligations.
- Const-trait obligations are introduced through const impls, `~const` bounds, const contexts, or feature gates.
- The fixture should type-check or run through the UI harness without annotated compiler diagnostics.

## Dependencies
- Imports `std::ops::{ControlFlow, FromResidual, Residual, Try}` into the test namespace.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.
- Exercises unstable const trait plumbing that connects parsing, feature gating, trait selection, and const-eval eligibility.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- The test depends on unstable feature gates; feature renames, stabilization, or removal can invalidate both syntax and expected diagnostics.

## Test/Build Signals
- Harness directive: `//@ check-pass`.
- Harness directive: `//@ compile-flags: -Znext-solver`.
- Inferred test mode: `check-pass`.
- No inline `//~` diagnostics were found, so successful checking/running is the primary signal.
