# Research: sources/rust/tests/ui/debuginfo/dest_prop_debuginfo-147485.rs

## Purpose
This build-pass library regression test covers issue 147485, ensuring optimized debuginfo remains valid when destination propagation interacts with local references and boolean expressions.

## Important APIs/Data Structures
The public API is `foo(a: bool, b: bool) -> bool`. It uses local references `c` and boolean local `d`.

## Control Flow
`foo()` initializes `c` to `&a`, contains an unreachable `if false` branch returning `*c`, computes `d = b && a`, conditionally reassigns `c = &b`, then returns `b`.

## Dependencies
It has no external dependencies beyond core Rust. The relevant compiler settings are `-g -O` and `#![crate_type = "lib"]`.

## Integration Points
The test targets MIR/LLVM optimization, destination propagation, reference locals, and debuginfo variable location emission.

## Risks
Because behavior is trivial, the value is in preserving the optimizer shape. Simplifying the unreachable branch or local assignments can remove the regression trigger.

## Test/Build Signals
Expected signal is successful optimized library compilation with debuginfo.
