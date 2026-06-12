# Research: sources/rust/tests/ui/lifetimes/mut-ref-owned-suggestion.rs
## Purpose
This UI test targets lifetime name resolution, elision, higher-ranked binders, region inference, borrow checking, and lifetime diagnostics. The file comment notes: ! Regression test for <https://github.com/rust-lang/rust/issues/150077> ! Tests that `&mut T` suggests `T`, not `mut T`, `&mut str` suggests `String`, not `str`, ! when recommending an owned value. It is expected to emit diagnostics annotated in the source.

## Important APIs/Data Structures
Top-level declarations include fn `with_fn`, fn `with_ref_mut_str`, fn `with_fn_has_return`, fn `with_dyn`, fn `trait_bound`, fn `nested_result`, struct `Holder`, fn `main`.

Key declared items:
- `fn with_fn`
- `fn with_ref_mut_str`
- `fn with_fn_has_return`
- `fn with_dyn`
- `fn trait_bound`
- `fn nested_result`
- `struct Holder`
- `fn main`

## Control Flow
The test enters through `main`, constructing or referencing the declared items so the compiler must type-check, lay out, link, or diagnose them. The flow is through signature checking and borrow/region constraints; calls, assignments, returns, and trait obligations force the lifetime relationships. The source contains 7 inline expected diagnostic marker(s), so the negative path is part of the intended control flow.

## Dependencies
- No explicit `use`, `extern crate`, `aux-build`, or feature dependency was found in this source file.

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to lifetime name resolution, elision, HRTB handling, region solving, borrow checking, and diagnostic suggestions.

## Risks
- diagnostic wording or span changes can break the UI expectation even when compiler behavior is still correct.
- region-inference diagnostics are sensitive to borrow-checker recovery and suggestion ranking.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. Inline diagnostic markers: 7 total; samples: `~^ ERROR: missing lifetime specifier`; `~^ ERROR: missing lifetime specifier`; `~^ ERROR: missing lifetime specifier`; `~^ ERROR: missing lifetime specifier`; `~^ ERROR: missing lifetime specifier`. The file uses Rust UI annotation comments, so span placement is part of the build signal.
