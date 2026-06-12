# Research: sources/rust/tests/ui/regions/region-invariant-static-error-reporting.rs
## Purpose
This file is a region/lifetime UI test for `region invariant static error reporting`. It records compiler behavior for this focused source fixture. The leading source comment notes: `This test checks that the error messages you get for this example`.

## Important APIs/Data Structures
- declares `Invariant`
- declares `mk_static`
- declares `unify`
- declares `main`

## Control Flow
- The file drives behavior through main function, loops/iteration, lifetime/region constraints.
- Primary callable bodies include: `mk_static`, `unify`, `main`.

## Dependencies
- No external dependency is visible in the listed source beyond the Rust standard/prelude context and compiletest harness.

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.

## Risks
- Borrow-checker and lifetime diagnostics can shift when inference, region propagation, or suggestion logic changes.

## Test/Build Signals
- Directive signal: `//@ dont-require-annotations: NOTE`
- Inline diagnostic expectation: `mk_static() //~ ERROR lifetime may not live long enough`
- Inline diagnostic expectation: `//~| NOTE assignment requires that `'a` must outlive `'static``
- Source size: 22 lines; non-comment Rust tokens are present in this listed file only.
