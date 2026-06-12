# Research: sources/rust/tests/ui/associated-type-bounds/name-same-as-generic-type-issue-128249.rs
## Purpose
This file is a associated type bounds UI test named `name same as generic type issue 128249`. It exercises diagnostic output using a compact Rust test case rather than production library code.

## Important APIs/Data Structures
- Traits: `Trait`, `takes`, `takes`, `takes`.
- Functions: `one`, `two`, `three`, `main`.
- Associated/type aliases: `Type`.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.
- `impl` blocks connect concrete types to traits or inherent associated items, creating lookup and projection paths.
- Annotated failing lines intentionally stop normal compilation with expected diagnostics.

## Dependencies
- No nonlocal dependencies are declared beyond the Rust core/std prelude and the UI test harness.

## Integration Points
- Inline `//~` annotations bind compiler diagnostics to exact source spans.
- The file feeds trait solving, projection normalization, associated item lookup, and diagnostic regression coverage.

## Risks
- Trait-solver behavior around opaque types, trait objects, or higher-ranked binders is easy to regress with normalization changes.
- Diagnostic wording and span placement are part of the test contract and can break the UI baseline even when semantics remain correct.

## Test/Build Signals
- Expected inline diagnostics: 3 marker(s), including `~^ ERROR trait takes 1 generic argument but 0 generic arguments were supplied`, `~^ ERROR trait takes 1 generic argument but 0 generic arguments were supplied`, `~^ ERROR trait takes 1 generic argument but 0 generic arguments were supplied`.

