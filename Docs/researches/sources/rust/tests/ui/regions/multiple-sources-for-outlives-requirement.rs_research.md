# Research: sources/rust/tests/ui/regions/multiple-sources-for-outlives-requirement.rs
## Purpose
This file is a region/lifetime UI test for `multiple sources for outlives requirement`. It records compiler behavior for this focused source fixture.

## Important APIs/Data Structures
- declares `outlives_indir`
- declares `foo`
- declares `main`

## Control Flow
- The file drives behavior through main function, loops/iteration, closures, lifetime/region constraints.
- Primary callable bodies include: `outlives_indir`, `foo`, `main`.

## Dependencies
- No external dependency is visible in the listed source beyond the Rust standard/prelude context and compiletest harness.

## Integration Points
- Integrated as a standalone Rust UI fixture with behavior inferred from code and inline annotations.

## Risks
- Borrow-checker and lifetime diagnostics can shift when inference, region propagation, or suggestion logic changes.

## Test/Build Signals
- Inline diagnostic expectation: `//~^ NOTE: requirements that the value outlives `'b` introduced here`
- Inline diagnostic expectation: `fn foo<'b>() { //~ NOTE: lifetime `'b` defined here`
- Inline diagnostic expectation: `outlives_indir::<'_, 'b, _>(&mut 1u32); //~ ERROR: temporary value dropped while borrowed`
- Inline diagnostic expectation: `//~^ NOTE: argument requires that borrow lasts for `'b``
- Inline diagnostic expectation: `//~| NOTE: creates a temporary value which is freed while still in use`
- Inline diagnostic expectation: `//~| NOTE: temporary value is freed at the end of this statement`
- Source size: 11 lines; non-comment Rust tokens are present in this listed file only.
