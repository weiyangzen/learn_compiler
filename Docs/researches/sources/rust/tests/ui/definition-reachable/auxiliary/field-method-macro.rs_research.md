# Research: sources/rust/tests/ui/definition-reachable/auxiliary/field-method-macro.rs

## Purpose
This auxiliary crate provides a declarative macro that reaches a private method through a crate-visible tuple field. It supports reachability tests for definitions exposed only through macro expansion.

## Important APIs/Data Structures
Module `n` defines public `B(pub(crate) p::C)` and `B::new()`. Private module `p` defines `C` and method `C::foo() -> i32`. Public macro `m()` expands to `n::B::new().0.foo()`.

## Control Flow
The macro expansion constructs `B`, accesses field `.0`, calls `foo()`, and yields `33`.

## Dependencies
It uses unstable `decl_macro` and no external crates.

## Integration Points
This crate is consumed by a UI run-pass test through `aux-build`, validating that rustc marks macro-reachable field and method definitions as reachable.

## Risks
Changing field visibility from `pub(crate)` or making `p` public would weaken the private reachability scenario.

## Test/Build Signals
Expected signal is successful auxiliary crate build and downstream macro call returning `33`.
