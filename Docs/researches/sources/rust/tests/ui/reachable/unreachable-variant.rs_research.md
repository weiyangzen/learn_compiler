# Research: sources/rust/tests/ui/reachable/unreachable-variant.rs
## Purpose
This file is a reachability and unreachable-code UI test for `unreachable variant`. It uses an auxiliary crate.

## Important APIs/Data Structures
- declares `main`

## Control Flow
- The file drives behavior through main function.
- Primary callable bodies include: `main`.

## Dependencies
- imports `extern crate unreachable_variant as other;`
- compiletest directive `//@ aux-build:unreachable_variant.rs`

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.
- Links to auxiliary build crate(s): `unreachable_variant.rs`.

## Risks
- Reachability warnings depend on diverging-expression analysis and lint placement.

## Test/Build Signals
- Directive signal: `//@ aux-build:unreachable_variant.rs`
- Inline diagnostic expectation: `let _x = other::super_sekrit::sooper_sekrit::baz; //~ ERROR is private`
- Source size: 7 lines; non-comment Rust tokens are present in this listed file only.
