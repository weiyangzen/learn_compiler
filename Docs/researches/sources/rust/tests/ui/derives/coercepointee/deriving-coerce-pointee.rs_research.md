# Research: sources/rust/tests/ui/derives/coercepointee/deriving-coerce-pointee.rs

## Purpose
This UI test covers built-in or compiler-recognized derive behavior for `deriving-coerce-pointee` in the
`coercepointee` area. It verifies generated impls, diagnostics, hygiene, repr/packed interactions, associated
types, bounds, helper attributes, or runtime correctness of derived methods.

## Important APIs/Data Structures
- feature gates: `derive_coerce_pointee`, `arbitrary_self_types`
- derive attributes: `CoercePointee`
- declared items: struct MyPointer (line 8), impl Copy for MyPointer<'_, T> (line 12), impl Clone for MyPointer<'_, T> (line 13), fn clone (line 14), impl core::ops::Deref for MyPointer<'a, T> (line 19), type Target (line 20), fn deref (line 21), struct MyValue (line 26), impl MyValue (line 27), fn through_pointer (line 28), trait MyTrait (line 33), fn through_trait (line 34); 5 more declarations

## Control Flow
The UI harness compiles and runs the test. `main` drives the scenario, usually by constructing local values,
calling generated methods/functions, or checking assertions. Runtime assertions are part of the pass
condition. Important function entry points include `clone`, `deref`, `through_pointer`, `through_trait`,
`through_trait_and_pointer`, `through_trait`, `through_trait_and_pointer`, `main`.

## Dependencies
- nightly feature gates: `derive_coerce_pointee`, `arbitrary_self_types`
- imports: `use std::marker::CoercePointee`

## Integration Points
- Integrated as a rustc UI test in the `derives` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects to derive macro expansion, generated trait impls, trait obligation solving, and diagnostic span selection.

## Risks
- A false pass could hide regressions if the test stops exercising the intended construct while still compiling; keep the central declarations and calls live.
- The test depends on unstable features, so parser or feature-gate changes can affect both accepted syntax and diagnostic order.
- Derive tests are sensitive to generated code shape, bounds inference, field order, packed-field moves, and changes to diagnostic suggestions.

## Test/Build Signals
- directives: `//@ run-pass`
- harness expectation: `run-pass`
- expected diagnostics: none inline in this source
- source size signal: 56 lines
