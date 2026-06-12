# Research: sources/rust/tests/ui/lazy-type-alias-impl-trait/freeze_cycle.rs
## Purpose
This UI test covers lazy type aliases involving `impl Trait`, opaque type inference, recursion, lifetime inference, and normalization behavior. The file comment notes: We rely on the fact that async/await futures are immovable in order to create self-referential borrows in the underlying coroutine.

## Important APIs/Data Structures
Top-level declarations include fn `main`, struct `ResumeTy`, impl `Send`, impl `Sync`, const `fn`, struct `GenFuture`, impl, impl, type `Output`, fn `poll`. Relevant crate/item attributes include `feature(coroutine_trait, negative_impls)`.

Key declared items:
- `fn main`
- `struct ResumeTy`
- `impl Send`
- `impl Sync`
- `const fn`
- `struct GenFuture`
- `impl`
- `impl`
- `type Output`
- `fn poll`

## Control Flow
The test enters through `main`, constructing or referencing the declared items so the compiler must type-check, lay out, link, or diagnose them. Alias definitions are expanded or normalized when used by functions, impls, bounds, or opaque return positions, which is the critical path under test.

## Dependencies
- `use std::ops::{Coroutine, CoroutineState}`
- `use std::task::{Poll, Context}`
- `use std::future::{Future}`
- `use std::ptr::NonNull`
- `use std::pin::Pin`
- `feature coroutine_trait`
- `feature negative_impls`

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to name resolution, type alias normalization, opaque type collection, trait solving, and well-formedness checks.

## Risks
- uses unstable feature gates, so parser/type-system changes can alter both behavior and diagnostics.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. No inline `ERROR` markers were found in the listed source, suggesting a pass-style test or diagnostics captured externally by harness mode. The file uses Rust UI annotation comments, so span placement is part of the build signal.
