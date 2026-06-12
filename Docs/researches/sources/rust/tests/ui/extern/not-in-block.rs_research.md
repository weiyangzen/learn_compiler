# Research: sources/rust/tests/ui/extern/not-in-block.rs

## Purpose
This UI test targets external linkage, ABI syntax, or FFI boundary behavior in `not-in-block`, keeping coverage on compiler handling of external symbols, foreign items, or ABI-sensitive constructs.

## Important APIs and Data Structures
functions: none_fn, c_fn; attributes: allow(missing_abi)

## Control Flow
top-level functions provide isolated compile-time fixtures rather than a complex runtime path; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/extern/not-in-block.rs`; paired stderr baseline `sources/rust/tests/ui/extern/not-in-block.stderr`

## Risks
diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; target ABI or linker differences can affect portability of the scenario

## Test and Build Signals
expected diagnostics are encoded inline (2 diagnostic marker(s))

Representative diagnostic markers: //~^ ERROR free function without a body
