# Research: sources/rust/tests/ui/raw-ref-op/raw-ref-temp.rs
## Purpose
This file is a raw reference operator UI test for `raw ref temp`. It depends on unstable feature gates. The leading source comment notes: `Ensure that we don't allow taking the address of temporary values`.

## Important APIs/Data Structures
- declares `main`

## Control Flow
- The file drives behavior through main function, macro expansion, lifetime/region constraints.
- Primary callable bodies include: `main`.

## Dependencies
- attribute `#![feature(type_ascription)]`

## Integration Points
- Integrated as a standalone Rust UI fixture with behavior inferred from code and inline annotations.

## Risks
- Feature-gated syntax or APIs may change as unstable language/compiler features evolve.

## Test/Build Signals
- Inline diagnostic expectation: `let ref_expr = &raw const 2; //~ ERROR cannot take address`
- Inline diagnostic expectation: `let mut_ref_expr = &raw mut 3; //~ ERROR cannot take address`
- Inline diagnostic expectation: `let ref_const = &raw const FOUR; //~ ERROR cannot take address`
- Inline diagnostic expectation: `let mut_ref_const = &raw mut FOUR; //~ ERROR cannot take address`
- Inline diagnostic expectation: `let field_ref_expr = &raw const (1, 2).0; //~ ERROR cannot take address`
- Inline diagnostic expectation: `let mut_field_ref_expr = &raw mut (1, 2).0; //~ ERROR cannot take address`
- Inline diagnostic expectation: `let field_ref = &raw const PAIR.0; //~ ERROR cannot take address`
- Inline diagnostic expectation: `let mut_field_ref = &raw mut PAIR.0; //~ ERROR cannot take address`
- Inline diagnostic expectation: `let index_ref_expr = &raw const [1, 2][0]; //~ ERROR cannot take address`
- Inline diagnostic expectation: `let mut_index_ref_expr = &raw mut [1, 2][0]; //~ ERROR cannot take address`
- Source size: 31 lines; non-comment Rust tokens are present in this listed file only.
