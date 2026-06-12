# Research: sources/rust/tests/ui/lifetimes/mismatched-lifetime-syntaxes-details/static.rs
## Purpose
This UI test targets lifetime name resolution, elision, higher-ranked binders, region inference, borrow checking, and lifetime diagnostics. It is expected to emit diagnostics annotated in the source.

## Important APIs/Data Structures
Top-level declarations include const `A`, static `B`, trait `Trait`, const `C`, impl `Trait`, const `C`, fn `ampersand`, struct `Brackets`, fn `brackets`, struct `Comma`, fn `comma`, fn `underscore`, const `NESTED`, fn `main`, plus 2 more. Relevant crate/item attributes include `deny(mismatched_lifetime_syntaxes)`.

Key declared items:
- `const A`
- `static B`
- `trait Trait`
- `const C`
- `impl Trait`
- `const C`
- `fn ampersand`
- `struct Brackets`
- `fn brackets`
- `struct Comma`
- `fn comma`
- `fn underscore`
- ... plus 4 more.

## Control Flow
The test enters through `main`, constructing or referencing the declared items so the compiler must type-check, lay out, link, or diagnose them. The flow is through signature checking and borrow/region constraints; calls, assignments, returns, and trait obligations force the lifetime relationships. The source contains 4 inline expected diagnostic marker(s), so the negative path is part of the intended control flow.

## Dependencies
- `use std::borrow::Cow`

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to lifetime name resolution, elision, HRTB handling, region solving, borrow checking, and diagnostic suggestions.

## Risks
- diagnostic wording or span changes can break the UI expectation even when compiler behavior is still correct.
- region-inference diagnostics are sensitive to borrow-checker recovery and suggestion ranking.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. Inline diagnostic markers: 4 total; samples: `~^ ERROR eliding a lifetime that's named elsewhere is confusing`; `~^ ERROR hiding a lifetime that's named elsewhere is confusing`; `~^ ERROR hiding a lifetime that's named elsewhere is confusing`; `~^ ERROR eliding a lifetime that's named elsewhere is confusing`. The file uses Rust UI annotation comments, so span placement is part of the build signal.
