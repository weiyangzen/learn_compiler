# Research: sources/rust/tests/ui/ptr_ops/issue-80309-safe.rs
## Purpose
This file is a raw pointer operation UI test for `issue 80309 safe`. It expected to compile and run. The leading source comment notes: `Regression test for issue #80309`.

## Important APIs/Data Structures
- declares `zero`
- declares `qux`
- declares `main`

## Control Flow
- The file drives behavior through main function, loops/iteration, macro expansion.
- Primary callable bodies include: `zero`, `qux`, `main`.

## Dependencies
- compiletest directive `//@ compile-flags: -O`

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.

## Risks
- The primary risk is accidental drift in parser/type-checker/lint diagnostics not reflected in this focused fixture.

## Test/Build Signals
- Directive signal: `//@ run-pass`
- Directive signal: `//@ compile-flags: -O`
- Source size: 16 lines; non-comment Rust tokens are present in this listed file only.
