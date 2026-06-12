# Research: sources/rust/tests/ui/lifetimes/late-bound-lifetime-parameters-60622.rs
## Purpose
This UI test targets lifetime name resolution, elision, higher-ranked binders, region inference, borrow checking, and lifetime diagnostics. The file comment notes: https://github.com/rust-lang/rust/issues/60622 It is expected to emit diagnostics annotated in the source.

## Important APIs/Data Structures
Top-level declarations include struct `Borked`, impl `Borked`, fn `a`, fn `run_wild`, fn `main`. Relevant crate/item attributes include `deny(warnings)`.

Key declared items:
- `struct Borked`
- `impl Borked`
- `fn a`
- `fn run_wild`
- `fn main`

## Control Flow
The test enters through `main`, constructing or referencing the declared items so the compiler must type-check, lay out, link, or diagnose them. The flow is through signature checking and borrow/region constraints; calls, assignments, returns, and trait obligations force the lifetime relationships. The source contains 3 inline expected diagnostic marker(s), so the negative path is part of the intended control flow.

## Dependencies
- No explicit `use`, `extern crate`, `aux-build`, or feature dependency was found in this source file.

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to lifetime name resolution, elision, HRTB handling, region solving, borrow checking, and diagnostic suggestions.

## Risks
- diagnostic wording or span changes can break the UI expectation even when compiler behavior is still correct.
- region-inference diagnostics are sensitive to borrow-checker recovery and suggestion ranking.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. Inline diagnostic markers: 3 total; samples: `~^ ERROR cannot specify lifetime arguments explicitly if late bound lifetime parameters ar`; `~| ERROR method takes 0 generic arguments but 1 generic argument`; `~| WARN this was previously accepted by the compiler but is being phased out; it will beco`. The file uses Rust UI annotation comments, so span placement is part of the build signal.
