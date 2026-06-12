# Research: sources/rust/tests/ui/pub/pub-restricted-non-path.rs
## Purpose
This file is a visibility and public interface UI test for `pub restricted non path`. It depends on unstable feature gates.

## Important APIs/Data Structures
- declares `afn`
- declares `main`

## Control Flow
- The file drives behavior through main function.
- Primary callable bodies include: `afn`, `main`.

## Dependencies
- attribute `#![feature(pub_restricted)]`

## Integration Points
- Integrated as a standalone Rust UI fixture with behavior inferred from code and inline annotations.

## Risks
- Visibility diagnostics depend on precise privacy reachability and path-resolution wording.
- Feature-gated syntax or APIs may change as unstable language/compiler features evolve.

## Test/Build Signals
- Inline diagnostic expectation: `pub (.) fn afn() {} //~ ERROR expected identifier`
- Source size: 5 lines; non-comment Rust tokens are present in this listed file only.
