# Research: sources/rust/tests/ui/extern/unsized-extern-derefmove.rs

## Purpose
This UI test targets external linkage, ABI syntax, or FFI boundary behavior in `unsized-extern-derefmove`, keeping coverage on compiler handling of external symbols, foreign items, or ABI-sensitive constructs.

## Important APIs and Data Structures
functions: make_device, main; types: Device; attributes: feature(extern_types)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; unsafe blocks/items appear where the language feature requires them; inline diagnostic comments identify the intended failure points

## Dependencies
foreign ABI blocks C

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/extern/unsized-extern-derefmove.rs`; paired stderr baseline `sources/rust/tests/ui/extern/unsized-extern-derefmove.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; target ABI or linker differences can affect portability of the scenario; unsafe constructs are intentional test inputs and should not be simplified away

## Test and Build Signals
expected diagnostics are encoded inline (5 diagnostic marker(s))

Feature attributes under test or enabled for setup: extern_types

Representative diagnostic markers: //~^ ERROR the size for values of type `Device` cannot be known; //~| ERROR the size for values of type `Device` cannot be known
