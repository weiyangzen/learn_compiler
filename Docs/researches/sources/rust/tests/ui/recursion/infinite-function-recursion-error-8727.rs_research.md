# Research: sources/rust/tests/ui/recursion/infinite-function-recursion-error-8727.rs
## Purpose
This file is a recursion, recursion-limit, or recursive-type UI test for `infinite function recursion error 8727`. It expected to fail compilation. The leading source comment notes: `https://github.com/rust-lang/rust/issues/8727`.

## Important APIs/Data Structures
- declares `generic`
- declares `main`

## Control Flow
- The file drives behavior through main function, loops/iteration, recursive type/function shape.
- Primary callable bodies include: `generic`, `main`.

## Dependencies
- compiletest directive `//@ compile-flags: --diagnostic-width=100 -Zwrite-long-types-to-disk=yes`

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.

## Risks
- Recursion-limit and recursive-type tests depend on cycle detection thresholds and overflow reporting.

## Test/Build Signals
- Directive signal: `//@ build-fail`
- Directive signal: `//@ compile-flags: --diagnostic-width=100 -Zwrite-long-types-to-disk=yes`
- Inline diagnostic expectation: `fn generic<T>() { //~ WARN function cannot return without recursing`
- Inline diagnostic expectation: `//~^^ ERROR reached the recursion limit while instantiating `generic::<Option<`
- Source size: 16 lines; non-comment Rust tokens are present in this listed file only.
