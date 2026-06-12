# Research: sources/rust/tests/ui/lifetimes/mismatched-lifetime-syntaxes-details/not-tied-to-crate.rs
## Purpose
This UI test targets lifetime name resolution, elision, higher-ranked binders, region inference, borrow checking, and lifetime diagnostics. The file comment notes: ! Ensure that the lint level of `mismatched_lifetime_syntaxes` can ! be adjusted by attributes not applied at the crate-level. It is expected to emit diagnostics annotated in the source.

## Important APIs/Data Structures
Top-level declarations include mod `foo`, fn `bar`, fn `baz`, fn `main`. Relevant crate/item attributes include `allow(mismatched_lifetime_syntaxes)`, `warn(mismatched_lifetime_syntaxes)`, `deny(mismatched_lifetime_syntaxes)`.

Key declared items:
- `mod foo`
- `fn bar`
- `fn baz`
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
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. Inline diagnostic markers: 2 total; samples: `~^ WARNING eliding a lifetime that's named elsewhere is confusing`; `~^ ERROR eliding a lifetime that's named elsewhere is confusing`. The file uses Rust UI annotation comments, so span placement is part of the build signal.
