# Research: sources/rust/tests/ui/recursion/recursive-reexports.rs
## Purpose
This file is a recursion, recursion-limit, or recursive-type UI test for `recursive reexports`. It uses an auxiliary crate.

## Important APIs/Data Structures
- declares `f`
- declares `main`

## Control Flow
- The file drives behavior through main function, recursive type/function shape.
- Primary callable bodies include: `f`, `main`.

## Dependencies
- imports `extern crate recursive_reexports;`
- compiletest directive `//@ aux-build:recursive_reexports.rs`

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.
- Links to auxiliary build crate(s): `recursive_reexports.rs`.

## Risks
- Recursion-limit and recursive-type tests depend on cycle detection thresholds and overflow reporting.

## Test/Build Signals
- Directive signal: `//@ aux-build:recursive_reexports.rs`
- Inline diagnostic expectation: `fn f() -> recursive_reexports::S {} //~ ERROR cannot find type `S` in crate `recursive_reexports``
- Source size: 7 lines; non-comment Rust tokens are present in this listed file only.
