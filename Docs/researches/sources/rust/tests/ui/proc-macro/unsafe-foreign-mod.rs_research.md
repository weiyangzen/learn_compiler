# Research: sources/rust/tests/ui/proc-macro/unsafe-foreign-mod.rs
## Purpose
This file is a proc-macro UI regression test for `unsafe foreign mod`. It expected to compile and run; contains unsafe/raw-pointer surface.

## Important APIs/Data Structures
- declares `T`
- declares `main`

## Control Flow
- The file drives behavior through main function, raw pointer or unsafe operations.
- Primary callable bodies include: `main`.

## Dependencies
- imports `extern crate macro_only_syntax;`
- compiletest directive `//@ proc-macro: macro-only-syntax.rs`

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.

## Risks
- Unsafe/raw-pointer cases rely on exact aliasing, validity, and representation rules; small MIR or optimizer changes may alter diagnostics or behavior.

## Test/Build Signals
- Directive signal: `//@ run-pass`
- Directive signal: `//@ proc-macro: macro-only-syntax.rs`
- Source size: 14 lines; non-comment Rust tokens are present in this listed file only.
