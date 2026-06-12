# Research: sources/rust/tests/ui/lifetimes/issue-76168-hr-outlives-3.rs
## Purpose
This UI test targets lifetime name resolution, elision, higher-ranked binders, region inference, borrow checking, and lifetime diagnostics. It is expected to emit diagnostics annotated in the source.

## Important APIs/Data Structures
Top-level declarations include fn `wrapper`, fn `main`. Relevant crate/item attributes include `feature(unboxed_closures)`.

Key declared items:
- `fn wrapper`
- `fn main`

## Control Flow
The test enters through `main`, constructing or referencing the declared items so the compiler must type-check, lay out, link, or diagnose them. The flow is through signature checking and borrow/region constraints; calls, assignments, returns, and trait obligations force the lifetime relationships. The source contains 4 inline expected diagnostic marker(s), so the negative path is part of the intended control flow.

## Dependencies
- `use std::future::Future`
- `feature unboxed_closures`

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to lifetime name resolution, elision, HRTB handling, region solving, borrow checking, and diagnostic suggestions.

## Risks
- uses unstable feature gates, so parser/type-system changes can alter both behavior and diagnostics.
- diagnostic wording or span changes can break the UI expectation even when compiler behavior is still correct.
- region-inference diagnostics are sensitive to borrow-checker recovery and suggestion ranking.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. Inline diagnostic markers: 4 total; samples: `~^ ERROR: expected a `FnOnce(&'a mut i32)` closure, found `i32``; `~| ERROR: expected a `FnOnce(&'a mut i32)` closure, found `i32``; `~| ERROR: expected a `FnOnce(&'a mut i32)` closure, found `i32``; `~^ ERROR: expected a `FnOnce(&'a mut i32)` closure, found `i32``. The file uses Rust UI annotation comments, so span placement is part of the build signal.
