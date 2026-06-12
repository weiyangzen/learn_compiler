# Research: sources/rust/tests/ui/lifetimes/no_lending_iterators.rs
## Purpose
This UI test targets lifetime name resolution, elision, higher-ranked binders, region inference, borrow checking, and lifetime diagnostics. It is expected to emit diagnostics annotated in the source.

## Important APIs/Data Structures
Top-level declarations include struct `Data`, impl `Iterator`, type `Item`, fn `next`, trait `Bar`, type `Item`, fn `poke`, impl `Bar`, type `Item`, fn `poke`, impl `Bar`, type `Item`, fn `poke`, fn `main`.

Key declared items:
- `struct Data`
- `impl Iterator`
- `type Item`
- `fn next`
- `trait Bar`
- `type Item`
- `fn poke`
- `impl Bar`
- `type Item`
- `fn poke`
- `impl Bar`
- `type Item`
- ... plus 2 more.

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
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. Inline diagnostic markers: 3 total; samples: `~^ ERROR associated type `Iterator::Item` is declared without lifetime parameters, so usin`; `~^ ERROR missing lifetime in associated type`; `~^ ERROR lifetime parameters or bounds on associated type `Item` do not match the trait de`. The file uses Rust UI annotation comments, so span placement is part of the build signal.
