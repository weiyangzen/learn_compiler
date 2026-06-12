# Research: sources/rust/tests/ui/lifetimes/mismatched-lifetime-syntaxes-details/mismatched-lifetime-syntaxes.rs
## Purpose
This UI test targets lifetime name resolution, elision, higher-ranked binders, region inference, borrow checking, and lifetime diagnostics. The file comment notes: ref to ref It is expected to emit diagnostics annotated in the source.

## Important APIs/Data Structures
Top-level declarations include struct `ContainsLifetime`, struct `S`, fn `explicit_bound_ref_to_implicit_ref`, fn `explicit_bound_ref_to_explicit_anonymous_ref`, fn `implicit_path_to_explicit_anonymous_path`, fn `explicit_anonymous_path_to_implicit_path`, fn `explicit_bound_path_to_implicit_path`, fn `explicit_bound_path_to_explicit_anonymous_path`, fn `implicit_ref_to_implicit_path`, fn `explicit_anonymous_ref_to_implicit_path`, fn `explicit_bound_ref_to_implicit_path`, fn `explicit_bound_ref_to_explicit_anonymous_path`, fn `implicit_path_to_implicit_ref`, fn `implicit_path_to_explicit_anonymous_ref`, plus 70 more. Relevant crate/item attributes include `deny(mismatched_lifetime_syntaxes)`.

Key declared items:
- `struct ContainsLifetime`
- `struct S`
- `fn explicit_bound_ref_to_implicit_ref`
- `fn explicit_bound_ref_to_explicit_anonymous_ref`
- `fn implicit_path_to_explicit_anonymous_path`
- `fn explicit_anonymous_path_to_implicit_path`
- `fn explicit_bound_path_to_implicit_path`
- `fn explicit_bound_path_to_explicit_anonymous_path`
- `fn implicit_ref_to_implicit_path`
- `fn explicit_anonymous_ref_to_implicit_path`
- `fn explicit_bound_ref_to_implicit_path`
- `fn explicit_bound_ref_to_explicit_anonymous_path`
- ... plus 72 more.

## Control Flow
The test enters through `main`, constructing or referencing the declared items so the compiler must type-check, lay out, link, or diagnose them. The flow is through signature checking and borrow/region constraints; calls, assignments, returns, and trait obligations force the lifetime relationships. The source contains 42 inline expected diagnostic marker(s), so the negative path is part of the intended control flow.

## Dependencies
- `use std::iter`

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to lifetime name resolution, elision, HRTB handling, region solving, borrow checking, and diagnostic suggestions.

## Risks
- diagnostic wording or span changes can break the UI expectation even when compiler behavior is still correct.
- region-inference diagnostics are sensitive to borrow-checker recovery and suggestion ranking.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. Inline diagnostic markers: 42 total; samples: `~^ ERROR eliding a lifetime that's named elsewhere is confusing`; `~^ ERROR eliding a lifetime that's named elsewhere is confusing`; `~^ ERROR hiding a lifetime that's elided elsewhere is confusing`; `~^ ERROR hiding a lifetime that's elided elsewhere is confusing`; `~^ ERROR hiding a lifetime that's named elsewhere is confusing`. The file uses Rust UI annotation comments, so span placement is part of the build signal.
