# Research: sources/rust/tests/ui/recursion/recursion.rs
## Purpose
This file is a recursion, recursion-limit, or recursive-type UI test for `recursion`. It expected to fail compilation.

## Important APIs/Data Structures
- declares `Nil`
- declares `Cons`
- declares `Dot`
- declares `dot`
- declares `test`
- declares `main`

## Control Flow
- The file drives behavior through main function, match expressions, loops/iteration, macro expansion, recursive type/function shape.
- Primary callable bodies include: `dot`, `test`, `main`.

## Dependencies
- compiletest directive `//@ compile-flags:-C overflow-checks=off --diagnostic-width=100 -Zwrite-long-types-to-disk=yes`

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.

## Risks
- Recursion-limit and recursive-type tests depend on cycle detection thresholds and overflow reporting.

## Test/Build Signals
- Directive signal: `//@ build-fail`
- Directive signal: `//@ compile-flags:-C overflow-checks=off --diagnostic-width=100 -Zwrite-long-types-to-disk=yes`
- Inline diagnostic expectation: `//~^ ERROR recursion limit`
- Source size: 24 lines; non-comment Rust tokens are present in this listed file only.
