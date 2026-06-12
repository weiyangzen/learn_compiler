# Research: sources/rust/tests/ui/associated-type-bounds/suggest-assoc-ty-bound-on-eq-bound.rs
## Purpose
This file is a associated type bounds UI test named `suggest assoc ty bound on eq bound`. It exercises diagnostic output using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `issue: <https://github.com/rust-lang/rust/issues/105056>`; `Don't suggest assoc ty bound in trait object types, that's not valid:`; `Don't suggest assoc ty bounds when we have parenthesized args (the underlying assoc type`; `binding `Output` isn't introduced by `=` but by `->`, suggesting `:` wouldn't be valid).`.

## Important APIs/Data Structures
- Traits: `object`, `object`, `object`, `object`, `object`, `Trait`, `object`.
- Implementations/projections: `impl Trait<T = Copy>)`, `impl Trait<T = std::fmt::Debug + Eq>)`, `impl Trait<T<> = 'static + for<'a> Fn(&'a ())>)`, `impl Fn() -> std::fmt::Debug)`.
- Functions: `f`, `g`, `h`, `i`, `main`.
- Associated/type aliases: `Obj`, `T`.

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
- Harness directives: `@ edition: 2021`.
- Expected inline diagnostics: 13 marker(s), including `~^ ERROR expected a type, found a trait`, `~| HELP you can add the `dyn` keyword if you want a trait object`, `~| HELP you might have meant to write a bound here`, `~^ ERROR expected a type, found a trait`, `~| HELP you can add the `dyn` keyword if you want a trait object`, `~| HELP you might have meant to write a bound here` and 7 more.

