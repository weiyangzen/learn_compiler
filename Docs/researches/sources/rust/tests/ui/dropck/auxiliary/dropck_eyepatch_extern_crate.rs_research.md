# Research: sources/rust/tests/ui/dropck/auxiliary/dropck_eyepatch_extern_crate.rs

## Purpose
This UI test targets drop check: outlives requirements, destructor ownership constraints, active borrows, and `Drop` impl well-formedness. The file-specific focus is `dropck_eyepatch_extern_crate.rs` (dropck eyepatch extern crate).

## Important APIs/Data Structures
- Types/traits/unions: `Dt`, `Dr`, `Pt`, `Pr`, `St`, `Sr`.
- Functions/methods: `drop`.
- Impl blocks of interest: `Drop for Dt<A>`, `Drop for Dr<'a, B>`, `Drop for Pt<A, B>`, `Drop for Pr<'a, 'b, B>`.
- Feature gates: `dropck_eyepatch`.
- Attributes/directives in code: `may_dangle`.

## Control Flow
- The flow is organized through helper functions such as `drop`, with compiletest invoking the crate as directed by the header annotations.
- The file contains 2 `unsafe` occurrence(s), usually around raw pointers, unsafe impls, extern blocks, or low-level compiler regression setup.

## Dependencies
- imports `std::fmt`.
- requires feature gates `dropck_eyepatch`.
- uses standard library APIs directly in the source.

## Integration Points
- Integrates trait solving, outlives inference, destructor-check analysis, variance/associated-type reasoning, and borrow-check diagnostics.
- Auxiliary-crate usage means metadata export/import must remain consistent across compiletest stages.

## Risks
- unstable feature gates may be renamed, stabilized, or have changed semantics.
- unsafe, raw-pointer, or extern setup must stay minimal so failures continue to reflect compiler behavior rather than accidental undefined behavior.
- dropck tests are sensitive to solver changes and implied outlives reasoning.

## Test/Build Signals
- A successful compile, expected compile failure, or lint emission is determined by the source directives and inline annotations.
- The source has 37 line(s), so review should focus on the local regression rather than broad project behavior.
