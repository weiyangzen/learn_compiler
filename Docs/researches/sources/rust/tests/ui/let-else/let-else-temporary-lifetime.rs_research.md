# Research: sources/rust/tests/ui/let-else/let-else-temporary-lifetime.rs
## Purpose
This UI test exercises `let ... else` parsing, type checking, borrow checking, divergence requirements, binding modes, and diagnostics. The file comment notes: cf. https://github.com/rust-lang/rust/pull/99518#issuecomment-1191520030 It is expected to emit diagnostics annotated in the source.

## Important APIs/Data Structures
Top-level declarations include static `TRACKER`, struct `Droppy`, impl `Drop`, fn `drop`, fn `foo`, fn `main`, struct `Foo`, impl, fn `drop`, fn `must_pass`.

Key declared items:
- `static TRACKER`
- `struct Droppy`
- `impl Drop`
- `fn drop`
- `fn foo`
- `fn main`
- `struct Foo`
- `impl`
- `fn drop`
- `fn must_pass`

## Control Flow
The test enters through `main`, constructing or referencing the declared items so the compiler must type-check, lay out, link, or diagnose them. The important branch is the refutable pattern: successful matches bind locals in the continuation, while the `else` block must diverge or emit the expected diagnostic. The source contains 1 inline expected diagnostic marker(s), so the negative path is part of the intended control flow.

## Dependencies
- `use std::fmt::Display`
- `use std::rc::Rc`
- `use std::sync::atomic::{AtomicU8, Ordering}`

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to parser recovery, HIR lowering, pattern usefulness/refutability checks, borrow checking, and diverging-expression typing.

## Risks
- diagnostic wording or span changes can break the UI expectation even when compiler behavior is still correct.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. Inline diagnostic markers: 1 total; samples: `NOTE: this test has to be the last block in the `main``. The file uses Rust UI annotation comments, so span placement is part of the build signal.
