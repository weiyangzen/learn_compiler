# Research: sources/rust/tests/ui/let-else/let-else-deref-coercion-annotated.rs
## Purpose
This UI test exercises `let ... else` parsing, type checking, borrow checking, divergence requirements, binding modes, and diagnostics. The file comment notes: Taken from https://github.com/rust-lang/rust/blob/6cc0a764e082d9c0abcf37a768d5889247ba13e2/compiler/rustc_typeck/src/check/_match.rs#L445-L462 We attempt to `let Bar::Present(_): &mut Bar = foo else { ... }` where foo is

## Important APIs/Data Structures
Top-level declarations include struct `Foo`, enum `Bar`, impl `Deref`, type `Target`, fn `deref`, impl `DerefMut`, fn `deref_mut`, impl `Bar`, fn `bar`, impl `Foo`, fn `set_bar_annotated`, fn `main`, mod `irrefutable`, struct `Foo`, plus 8 more.

Key declared items:
- `struct Foo`
- `enum Bar`
- `impl Deref`
- `type Target`
- `fn deref`
- `impl DerefMut`
- `fn deref_mut`
- `impl Bar`
- `fn bar`
- `impl Foo`
- `fn set_bar_annotated`
- `fn main`
- ... plus 10 more.

## Control Flow
The test enters through `main`, constructing or referencing the declared items so the compiler must type-check, lay out, link, or diagnose them. The important branch is the refutable pattern: successful matches bind locals in the continuation, while the `else` block must diverge or emit the expected diagnostic.

## Dependencies
- `use std::ops::{Deref, DerefMut}`
- `use std::ops::{Deref, DerefMut}`

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to parser recovery, HIR lowering, pattern usefulness/refutability checks, borrow checking, and diverging-expression typing.

## Risks
- the main risk is losing the exact compiler phase that currently triggers this regression test.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. No inline `ERROR` markers were found in the listed source, suggesting a pass-style test or diagnostics captured externally by harness mode. The file uses Rust UI annotation comments, so span placement is part of the build signal.
