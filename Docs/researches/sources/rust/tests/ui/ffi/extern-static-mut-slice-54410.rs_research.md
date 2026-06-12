# Research: sources/rust/tests/ui/ffi/extern-static-mut-slice-54410.rs

## Purpose
This UI test targets FFI layout and foreign static handling in `extern-static-mut-slice-54410`, using a small Rust crate to pin the intended compiler behavior.

## Important APIs and Data Structures
functions: main; statics: symbol

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; unsafe blocks/items appear where the language feature requires them; inline diagnostic comments identify the intended failure points

## Dependencies
foreign ABI blocks C

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/ffi/extern-static-mut-slice-54410.rs`; paired stderr baseline `sources/rust/tests/ui/ffi/extern-static-mut-slice-54410.stderr`

## Risks
diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; target ABI or linker differences can affect portability of the scenario; unsafe constructs are intentional test inputs and should not be simplified away

## Test and Build Signals
expected diagnostics are encoded inline (1 diagnostic marker(s))

Representative diagnostic markers: //~^ ERROR the size for values of type `[i8]` cannot be known at compilation time
