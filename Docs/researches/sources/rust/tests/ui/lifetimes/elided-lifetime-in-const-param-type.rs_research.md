# Research: sources/rust/tests/ui/lifetimes/elided-lifetime-in-const-param-type.rs
## Purpose
This UI test targets lifetime name resolution, elision, higher-ranked binders, region inference, borrow checking, and lifetime diagnostics. The file comment notes: ! Regression test for <https://github.com/rust-lang/rust/issues/143413> ! The anonymous lifetime in `c(&())` is desugared by the resolver as an extra lifetime parameter ! at the end of the `for` binder. Verify that lower It is expected to emit diagnostics annotated in the source.

## Important APIs/Data Structures
Top-level declarations include trait `D`, type `A`, fn `main`.

Key declared items:
- `trait D`
- `type A`
- `fn main`

## Control Flow
The test enters through `main`, constructing or referencing the declared items so the compiler must type-check, lay out, link, or diagnose them. The flow is through signature checking and borrow/region constraints; calls, assignments, returns, and trait obligations force the lifetime relationships. The source contains 2 inline expected diagnostic marker(s), so the negative path is part of the intended control flow.

## Dependencies
- No explicit `use`, `extern crate`, `aux-build`, or feature dependency was found in this source file.

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to lifetime name resolution, elision, HRTB handling, region solving, borrow checking, and diagnostic suggestions.

## Risks
- diagnostic wording or span changes can break the UI expectation even when compiler behavior is still correct.
- region-inference diagnostics are sensitive to borrow-checker recovery and suggestion ranking.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. Inline diagnostic markers: 2 total; samples: `~^ ERROR cannot find type `c` in this scope`; `~| ERROR only lifetime parameters can be used in this context`. The file uses Rust UI annotation comments, so span placement is part of the build signal.
