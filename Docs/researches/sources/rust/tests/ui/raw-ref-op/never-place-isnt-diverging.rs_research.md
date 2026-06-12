# Research: sources/rust/tests/ui/raw-ref-op/never-place-isnt-diverging.rs
## Purpose
This file is a raw reference operator UI test for `never place isnt diverging`. It contains unsafe/raw-pointer surface; depends on unstable feature gates. The leading source comment notes: `Since `*x` is `!`, HIR typeck used to think that it diverges`.

## Important APIs/Data Structures
- declares `make_up_a_value`
- declares `make_up_a_pointer`
- declares `main`

## Control Flow
- The file drives behavior through main function, raw pointer or unsafe operations.
- Primary callable bodies include: `make_up_a_value`, `make_up_a_pointer`, `main`.

## Dependencies
- attribute `#![feature(never_type)]`

## Integration Points
- Integrated as a standalone Rust UI fixture with behavior inferred from code and inline annotations.

## Risks
- Unsafe/raw-pointer cases rely on exact aliasing, validity, and representation rules; small MIR or optimizer changes may alter diagnostics or behavior.
- Feature-gated syntax or APIs may change as unstable language/compiler features evolve.

## Test/Build Signals
- Inline diagnostic expectation: `//~^ ERROR mismatched types`
- Source size: 22 lines; non-comment Rust tokens are present in this listed file only.
