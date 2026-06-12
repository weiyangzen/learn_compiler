# Research: sources/rust/tests/ui/pub/pub-reexport-priv-extern-crate.rs
## Purpose
This file is a visibility and public interface UI test for `pub reexport priv extern crate`. It records compiler behavior for this focused source fixture. The leading source comment notes: `Check that `foo1::core2` has the reexport's visibility and is accessible.`.

## Important APIs/Data Structures
- declares `main`

## Control Flow
- The file drives behavior through main function.
- Primary callable bodies include: `main`.

## Dependencies
- imports `extern crate core;`
- imports `use crate::foo1::core; //~ ERROR crate import `core` is private`

## Integration Points
- Integrated as a standalone Rust UI fixture with behavior inferred from code and inline annotations.

## Risks
- Visibility diagnostics depend on precise privacy reachability and path-resolution wording.

## Test/Build Signals
- Inline diagnostic expectation: `pub use core as reexported_core; //~ ERROR `core` is private and cannot be re-exported`
- Inline diagnostic expectation: `//~^ WARN this was previously accepted`
- Inline diagnostic expectation: `pub use self::core as core2; //~ ERROR extern crate `core` is private and cannot be re-exported`
- Inline diagnostic expectation: `use crate::foo1::core; //~ ERROR crate import `core` is private`
- Inline diagnostic expectation: `pub use crate::foo2::bar::core; //~ ERROR crate import `core` is private`
- Source size: 25 lines; non-comment Rust tokens are present in this listed file only.
