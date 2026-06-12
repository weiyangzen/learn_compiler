# Research: sources/rust/tests/ui/lifetimes/lifetime-doesnt-live-long-enough.rs
## Purpose
This UI test targets lifetime name resolution, elision, higher-ranked binders, region inference, borrow checking, and lifetime diagnostics. The file comment notes: is now well formed. RFC 2093 It is expected to emit diagnostics annotated in the source.

## Important APIs/Data Structures
Top-level declarations include trait `ListItem`, fn `list_name`, trait `Collection`, struct `List`, impl, fn `len`, struct `Foo`, trait `X`, fn `foo`, fn `bar`, fn `baz`, trait `TraitB`, struct `Nested`, impl, plus 3 more.

Key declared items:
- `trait ListItem`
- `fn list_name`
- `trait Collection`
- `struct List`
- `impl`
- `fn len`
- `struct Foo`
- `trait X`
- `fn foo`
- `fn bar`
- `fn baz`
- `trait TraitB`
- ... plus 5 more.

## Control Flow
The test enters through `main`, constructing or referencing the declared items so the compiler must type-check, lay out, link, or diagnose them. The flow is through signature checking and borrow/region constraints; calls, assignments, returns, and trait obligations force the lifetime relationships. The source contains 6 inline expected diagnostic marker(s), so the negative path is part of the intended control flow.

## Dependencies
- No explicit `use`, `extern crate`, `aux-build`, or feature dependency was found in this source file.

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to lifetime name resolution, elision, HRTB handling, region solving, borrow checking, and diagnostic suggestions.

## Risks
- diagnostic wording or span changes can break the UI expectation even when compiler behavior is still correct.
- region-inference diagnostics are sensitive to borrow-checker recovery and suggestion ranking.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. Inline diagnostic markers: 6 total; samples: `~^ ERROR may not live long enough`; `~^ ERROR may not live long enough`; `~^ ERROR may not live long enough`; `~^ ERROR may not live long enough`; `~^ ERROR may not live long enough`. The file uses Rust UI annotation comments, so span placement is part of the build signal.
