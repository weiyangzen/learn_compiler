# Research: sources/rust/tests/ui/regions/region-object-lifetime-3.rs
## Purpose
This file is a region/lifetime UI test for `region object lifetime 3`. It expected to type-check successfully. The leading source comment notes: `Various tests related to testing how region inference works`.

## Important APIs/Data Structures
- declares `Foo`
- declares `borrowed`
- declares `borrowed_receiver_related_lifetimes`
- declares `main`

## Control Flow
- The file drives behavior through main function, lifetime/region constraints.
- Primary callable bodies include: `borrowed`, `borrowed_receiver_related_lifetimes`, `main`.

## Dependencies
- attribute `#![allow(warnings)]`

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.

## Risks
- Borrow-checker and lifetime diagnostics can shift when inference, region propagation, or suggestion logic changes.

## Test/Build Signals
- Directive signal: `//@ check-pass`
- Source size: 18 lines; non-comment Rust tokens are present in this listed file only.
