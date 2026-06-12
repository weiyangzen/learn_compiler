# Research: sources/rust/tests/ui/let-else/let-else-binding-explicit-mut-borrow.rs
## Purpose
This UI test exercises `let ... else` parsing, type checking, borrow checking, divergence requirements, binding modes, and diagnostics. The file comment notes: Slightly different from explicit-mut-annotated -- this won't show an error until borrowck. Should it show a type error instead? It is expected to emit diagnostics annotated in the source.

## Important APIs/Data Structures
Top-level declarations include fn `main`.

Key declared items:
- `fn main`

## Control Flow
The test enters through `main`, constructing or referencing the declared items so the compiler must type-check, lay out, link, or diagnose them. The important branch is the refutable pattern: successful matches bind locals in the continuation, while the `else` block must diverge or emit the expected diagnostic. The source contains 1 inline expected diagnostic marker(s), so the negative path is part of the intended control flow.

## Dependencies
- No explicit `use`, `extern crate`, `aux-build`, or feature dependency was found in this source file.

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to parser recovery, HIR lowering, pattern usefulness/refutability checks, borrow checking, and diverging-expression typing.

## Risks
- diagnostic wording or span changes can break the UI expectation even when compiler behavior is still correct.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. Inline diagnostic markers: 1 total; samples: `~^ ERROR cannot borrow data in a `&` reference as mutable`. The file uses Rust UI annotation comments, so span placement is part of the build signal.
