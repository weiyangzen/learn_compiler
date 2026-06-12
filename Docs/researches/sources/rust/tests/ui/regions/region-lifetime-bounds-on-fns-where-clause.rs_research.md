# Research: sources/rust/tests/ui/regions/region-lifetime-bounds-on-fns-where-clause.rs
## Purpose
This file is a region/lifetime UI test for `region lifetime bounds on fns where clause`. It records compiler behavior for this focused source fixture. The leading source comment notes: `Note: this is legal because of the `'b:'a` declaration.`.

## Important APIs/Data Structures
- declares `a`
- declares `b`
- declares `c`
- declares `d`
- declares `e`
- declares `main`

## Control Flow
- The file drives behavior through main function, lifetime/region constraints.
- Primary callable bodies include: `a`, `b`, `c`, `d`, `e`, `main`.

## Dependencies
- No external dependency is visible in the listed source beyond the Rust standard/prelude context and compiletest harness.

## Integration Points
- Integrated as a standalone Rust UI fixture with behavior inferred from code and inline annotations.

## Risks
- Borrow-checker and lifetime diagnostics can shift when inference, region propagation, or suggestion logic changes.

## Test/Build Signals
- Inline diagnostic expectation: `*x = *y; //~ ERROR: lifetime may not live long enough`
- Inline diagnostic expectation: `a(x, y); //~ ERROR: lifetime may not live long enough`
- Inline diagnostic expectation: `//~^ ERROR mismatched types [E0308]`
- Source size: 30 lines; non-comment Rust tokens are present in this listed file only.
