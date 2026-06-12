# Research: sources/rust/tests/ui/regions/region-borrow-params-issue-29793-small.rs
## Purpose
This file is a region/lifetime UI test for `region borrow params issue 29793 small`. It records compiler behavior for this focused source fixture. The leading source comment notes: `Issue #29793, small regression tests: do not let borrows of`.

## Important APIs/Data Structures
- declares `escaping_borrow_of_closure_params_1`
- declares `escaping_borrow_of_closure_params_2`
- declares `move_of_closure_params`
- declares `ok_borrow_of_fn_params`
- declares `escaping_borrow_of_fn_params_1`
- declares `g`
- declares `escaping_borrow_of_fn_params_2`
- declares `move_of_fn_params`
- declares `escaping_borrow_of_method_params_1`
- declares `S`
- declares `escaping_borrow_of_method_params_2`
- declares `move_of_method_params`
- declares `escaping_borrow_of_trait_impl_params_1`
- declares `T`

## Control Flow
- The file drives behavior through main function, loops/iteration, closures, lifetime/region constraints.
- Primary callable bodies include: `escaping_borrow_of_closure_params_1`, `escaping_borrow_of_closure_params_2`, `move_of_closure_params`, `ok_borrow_of_fn_params`, `escaping_borrow_of_fn_params_1`, `g`, `escaping_borrow_of_fn_params_2`, `move_of_fn_params`, `escaping_borrow_of_method_params_1`, `escaping_borrow_of_method_params_2`.

## Dependencies
- No external dependency is visible in the listed source beyond the Rust standard/prelude context and compiletest harness.

## Integration Points
- Integrated as a standalone Rust UI fixture with behavior inferred from code and inline annotations.

## Risks
- Borrow-checker and lifetime diagnostics can shift when inference, region propagation, or suggestion logic changes.

## Test/Build Signals
- Inline diagnostic expectation: `//~^ ERROR E0373`
- Inline diagnostic expectation: `//~| ERROR E0373`
- Source size: 212 lines; non-comment Rust tokens are present in this listed file only.
