# Research: sources/rust/tests/ui/lifetimes/constructor-lifetime-early-binding-error.rs
## Purpose
This UI test targets lifetime name resolution, elision, higher-ranked binders, region inference, borrow checking, and lifetime diagnostics. The file comment notes: ! Tests that all lifetime parameters in struct (`S`) and enum (`E`) constructors are ! treated as early bound, similar to associated items, rather than late bound as in manual ! constructors. It is expected to emit diagnostics annotated in the source.

## Important APIs/Data Structures
Top-level declarations include struct `S`, enum `E`, fn `main`.

Key declared items:
- `struct S`
- `enum E`
- `fn main`

## Control Flow
The test enters through `main`, constructing or referencing the declared items so the compiler must type-check, lay out, link, or diagnose them. The flow is through signature checking and borrow/region constraints; calls, assignments, returns, and trait obligations force the lifetime relationships. The source contains 4 inline expected diagnostic marker(s), so the negative path is part of the intended control flow.

## Dependencies
- No explicit `use`, `extern crate`, `aux-build`, or feature dependency was found in this source file.

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to lifetime name resolution, elision, HRTB handling, region solving, borrow checking, and diagnostic suggestions.

## Risks
- diagnostic wording or span changes can break the UI expectation even when compiler behavior is still correct.
- region-inference diagnostics are sensitive to borrow-checker recovery and suggestion ranking.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. Inline diagnostic markers: 4 total; samples: `~^ ERROR struct takes 2 lifetime arguments`; `~^ ERROR struct takes 2 lifetime arguments`; `~^ ERROR enum takes 2 lifetime arguments`; `~^ ERROR enum takes 2 lifetime arguments`. The file uses Rust UI annotation comments, so span placement is part of the build signal.
