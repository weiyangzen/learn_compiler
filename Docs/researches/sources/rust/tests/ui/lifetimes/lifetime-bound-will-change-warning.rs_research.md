# Research: sources/rust/tests/ui/lifetimes/lifetime-bound-will-change-warning.rs
## Purpose
This UI test targets lifetime name resolution, elision, higher-ranked binders, region inference, borrow checking, and lifetime diagnostics. The file comment notes: Test that various corner cases cause an error. These are tests that used to pass before we tweaked object defaults. It is expected to emit diagnostics annotated in the source.

## Important APIs/Data Structures
Top-level declarations include fn `just_ref`, fn `ref_obj`, fn `test1`, fn `test1cc`, fn `test2`, fn `test2cc`, fn `test3`, fn `test3cc`, fn `main`. Relevant crate/item attributes include `allow(dead_code)`, `allow(unused_variables)`.

Key declared items:
- `fn just_ref`
- `fn ref_obj`
- `fn test1`
- `fn test1cc`
- `fn test2`
- `fn test2cc`
- `fn test3`
- `fn test3cc`
- `fn main`

## Control Flow
The test enters through `main`, constructing or referencing the declared items so the compiler must type-check, lay out, link, or diagnose them. The flow is through signature checking and borrow/region constraints; calls, assignments, returns, and trait obligations force the lifetime relationships. The source contains 2 inline expected diagnostic marker(s), so the negative path is part of the intended control flow.

## Dependencies
- `extern crate lifetime_bound_will_change_warning_lib as lib`

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to lifetime name resolution, elision, HRTB handling, region solving, borrow checking, and diagnostic suggestions.

## Risks
- diagnostic wording or span changes can break the UI expectation even when compiler behavior is still correct.
- auxiliary-crate compilation order and crate metadata are part of the test surface.
- region-inference diagnostics are sensitive to borrow-checker recovery and suggestion ranking.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. Inline diagnostic markers: 2 total; samples: `~^ ERROR borrowed data escapes`; `~^ ERROR borrowed data escapes`. The file uses Rust UI annotation comments, so span placement is part of the build signal.
