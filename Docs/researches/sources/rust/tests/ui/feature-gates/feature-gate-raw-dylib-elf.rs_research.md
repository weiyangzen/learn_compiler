# Research: sources/rust/tests/ui/feature-gates/feature-gate-raw-dylib-elf.rs

## Purpose
This UI test verifies that the `raw_dylib_elf` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
functions: main; attributes: link(name = "meow", kind = "raw-dylib")

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; unsafe blocks/items appear where the language feature requires them; inline diagnostic comments identify the intended failure points

## Dependencies
foreign ABI blocks C

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-raw-dylib-elf.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-raw-dylib-elf.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; target ABI or linker differences can affect portability of the scenario; cfg and target filtering must stay aligned with supported platforms; unsafe constructs are intentional test inputs and should not be simplified away

## Test and Build Signals
target/test filters: //@ only-elf, //@ needs-dynamic-linking; expected diagnostics are encoded inline (1 diagnostic marker(s))

Notable harness directives: //@ only-elf; //@ needs-dynamic-linking

Representative diagnostic markers: //~ ERROR: link kind `raw-dylib` is unstable on ELF platforms
