# Research: sources/rust/tests/ui/extern/no-mangle-associated-fn.rs

## Purpose
This UI test targets external linkage, ABI syntax, or FFI boundary behavior in `no-mangle-associated-fn`, keeping coverage on compiler handling of external symbols, foreign items, or ABI-sensitive constructs.

## Important APIs and Data Structures
structs: Foo; traits: Bar; impls: Foo, Bar for Foo; functions: foo, qux, main, bar, baz; attributes: no_mangle

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; unsafe blocks/items appear where the language feature requires them; inline diagnostic comments identify the intended failure points

## Dependencies
aux-build crates no-mangle-associated-fn.rs; extern crates no_mangle_associated_fn; foreign ABI blocks Rust

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/extern/no-mangle-associated-fn.rs`; paired stderr baseline `sources/rust/tests/ui/extern/no-mangle-associated-fn.stderr`

## Risks
diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; target ABI or linker differences can affect portability of the scenario; unsafe constructs are intentional test inputs and should not be simplified away

## Test and Build Signals
run-pass execution is expected after successful compilation; auxiliary crates: no-mangle-associated-fn.rs; expected diagnostics are encoded inline (1 diagnostic marker(s))

Notable harness directives: //@ aux-build: no-mangle-associated-fn.rs; //@ run-pass

Representative diagnostic markers: //~ WARN trait `Bar` is never used
