# Research: sources/rust/tests/ui/lifetimes/E0106-trailing-comma-in-lifetime-suggestion.rs
## Purpose
This UI test targets lifetime name resolution, elision, higher-ranked binders, region inference, borrow checking, and lifetime diagnostics. The file comment notes: Regression test for <https://github.com/rust-lang/rust/issues/154600>. When suggesting lifetime parameters for empty angle brackets like `Foo<>`, the suggestion should not include a trailing comma (e.g., `Foo<'a>` not `F It is expected to emit diagnostics annotated in the source.

## Important APIs/Data Structures
Top-level declarations include struct `Foo`, type `A`, struct `Bar`, type `B`. Relevant crate/item attributes include `crate_type = "lib"`.

Key declared items:
- `struct Foo`
- `type A`
- `struct Bar`
- `type B`

## Control Flow
The compiler harness processes item declarations directly; behavior is triggered during parsing, lowering, type checking, layout, or codegen as applicable. The flow is through signature checking and borrow/region constraints; calls, assignments, returns, and trait obligations force the lifetime relationships. The source contains 2 inline expected diagnostic marker(s), so the negative path is part of the intended control flow.

## Dependencies
- No explicit `use`, `extern crate`, `aux-build`, or feature dependency was found in this source file.

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to lifetime name resolution, elision, HRTB handling, region solving, borrow checking, and diagnostic suggestions.

## Risks
- diagnostic wording or span changes can break the UI expectation even when compiler behavior is still correct.
- region-inference diagnostics are sensitive to borrow-checker recovery and suggestion ranking.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. Inline diagnostic markers: 2 total; samples: `~^ ERROR missing lifetime specifier [E0106]`; `~^ ERROR missing lifetime specifier [E0106]`. The file uses Rust UI annotation comments, so span placement is part of the build signal.
