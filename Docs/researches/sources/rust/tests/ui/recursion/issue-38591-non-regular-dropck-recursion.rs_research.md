# Research: sources/rust/tests/ui/recursion/issue-38591-non-regular-dropck-recursion.rs
## Purpose
This file is a recursion, recursion-limit, or recursive-type UI test for `issue 38591 non regular dropck recursion`. It records compiler behavior for this focused source fixture. The leading source comment notes: ``S` is infinitely recursing so it's not possible to generate a finite`.

## Important APIs/Data Structures
- declares `S`
- declares `f`
- declares `main`

## Control Flow
- The file drives behavior through main function, loops/iteration, lifetime/region constraints, recursive type/function shape.
- Primary callable bodies include: `f`, `main`.

## Dependencies
- compiletest directive `//@ compile-flags: -Zwrite-long-types-to-disk=yes`

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.

## Risks
- Recursion-limit and recursive-type tests depend on cycle detection thresholds and overflow reporting.

## Test/Build Signals
- Directive signal: `//@ compile-flags: -Zwrite-long-types-to-disk=yes`
- Inline diagnostic expectation: `fn f(x: S<u32>) {} //~ ERROR overflow while adding drop-check rules for `S<u32>``
- Source size: 17 lines; non-comment Rust tokens are present in this listed file only.
