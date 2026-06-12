# Research: sources/rust/tests/ui/let-else/let-else-brace-before-else.rs
## Purpose
This UI test exercises `let ... else` parsing, type checking, borrow checking, divergence requirements, binding modes, and diagnostics. It is expected to emit diagnostics annotated in the source.

## Important APIs/Data Structures
Top-level declarations include fn `main`, fn `unsafe_fn`.

Key declared items:
- `fn main`
- `fn unsafe_fn`

## Control Flow
The test enters through `main`, constructing or referencing the declared items so the compiler must type-check, lay out, link, or diagnose them. The important branch is the refutable pattern: successful matches bind locals in the continuation, while the `else` block must diverge or emit the expected diagnostic. The source contains 3 inline expected diagnostic marker(s), so the negative path is part of the intended control flow.

## Dependencies
- No explicit `use`, `extern crate`, `aux-build`, or feature dependency was found in this source file.

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to parser recovery, HIR lowering, pattern usefulness/refutability checks, borrow checking, and diverging-expression typing.

## Risks
- diagnostic wording or span changes can break the UI expectation even when compiler behavior is still correct.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. Inline diagnostic markers: 3 total; samples: `~^ ERROR right curly brace `}` before `else` in a `let...else` statement not allowed`; `~^ ERROR right curly brace `}` before `else` in a `let...else` statement not allowed`; `~^ ERROR right curly brace `}` before `else` in a `let...else` statement not allowed`. The file uses Rust UI annotation comments, so span placement is part of the build signal.
