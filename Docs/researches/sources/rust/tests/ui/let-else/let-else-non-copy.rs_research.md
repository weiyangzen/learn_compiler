# Research: sources/rust/tests/ui/let-else/let-else-non-copy.rs
## Purpose
This UI test exercises `let ... else` parsing, type checking, borrow checking, divergence requirements, binding modes, and diagnostics. The file comment notes: This is derived from a change to compiler/rustc_codegen_llvm/src/debuginfo/metadata.rs, in preparation for adopting let-else within the compiler (thanks @est31): ```

## Important APIs/Data Structures
Top-level declarations include struct `Copyable`, enum `NonCopy`, struct `Wrapper`, fn `let_else`, fn `if_let`, fn `main`. Relevant crate/item attributes include `allow(unused)`.

Key declared items:
- `struct Copyable`
- `enum NonCopy`
- `struct Wrapper`
- `fn let_else`
- `fn if_let`
- `fn main`

## Control Flow
The test enters through `main`, constructing or referencing the declared items so the compiler must type-check, lay out, link, or diagnose them. The important branch is the refutable pattern: successful matches bind locals in the continuation, while the `else` block must diverge or emit the expected diagnostic.

## Dependencies
- No explicit `use`, `extern crate`, `aux-build`, or feature dependency was found in this source file.

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to parser recovery, HIR lowering, pattern usefulness/refutability checks, borrow checking, and diverging-expression typing.

## Risks
- the main risk is losing the exact compiler phase that currently triggers this regression test.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. No inline `ERROR` markers were found in the listed source, suggesting a pass-style test or diagnostics captured externally by harness mode. The file uses Rust UI annotation comments, so span placement is part of the build signal.
