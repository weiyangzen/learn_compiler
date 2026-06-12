# Research: sources/rust/tests/ui/regions/closure-in-projection-issue-97405.rs
## Purpose
This file is a region/lifetime UI test for `closure in projection issue 97405`. It records compiler behavior for this focused source fixture. The leading source comment notes: `Regression test for #97405.`.

## Important APIs/Data Structures
- declares `opaque`
- declares `assert_static`
- declares `good_generic_fn`
- declares `bad_generic_fn`
- declares `main`

## Control Flow
- The file drives behavior through main function, loops/iteration, closures, lifetime/region constraints.
- Primary callable bodies include: `opaque`, `assert_static`, `good_generic_fn`, `bad_generic_fn`, `main`.

## Dependencies
- compiletest directive `//@ edition:2018`

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.

## Risks
- Borrow-checker and lifetime diagnostics can shift when inference, region propagation, or suggestion logic changes.

## Test/Build Signals
- Directive signal: `//@ edition:2018`
- Directive signal: `//@ check-fail`
- Inline diagnostic expectation: `//~^ ERROR the associated type `<impl Iterator as Iterator>::Item` may not live long enough`
- Source size: 32 lines; non-comment Rust tokens are present in this listed file only.
