# Research: sources/rust/tests/ui/lazy-type-alias-impl-trait/branches.rs
## Purpose
This UI test covers lazy type aliases involving `impl Trait`, opaque type inference, recursion, lifetime inference, and normalization behavior. It is expected to emit diagnostics annotated in the source.

## Important APIs/Data Structures
Top-level declarations include type `Foo`, fn `foo`, type `Bar`, fn `bar`, fn `main`. Relevant crate/item attributes include `feature(type_alias_impl_trait)`.

Key declared items:
- `type Foo`
- `fn foo`
- `type Bar`
- `fn bar`
- `fn main`

## Control Flow
The test enters through `main`, constructing or referencing the declared items so the compiler must type-check, lay out, link, or diagnose them. Alias definitions are expanded or normalized when used by functions, impls, bounds, or opaque return positions, which is the critical path under test. The source contains 1 inline expected diagnostic marker(s), so the negative path is part of the intended control flow.

## Dependencies
- `feature type_alias_impl_trait`

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to name resolution, type alias normalization, opaque type collection, trait solving, and well-formedness checks.

## Risks
- uses unstable feature gates, so parser/type-system changes can alter both behavior and diagnostics.
- diagnostic wording or span changes can break the UI expectation even when compiler behavior is still correct.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. Inline diagnostic markers: 1 total; samples: `~^ ERROR  a value of type `Bar` cannot be built from an iterator over elements of type `_``. The file uses Rust UI annotation comments, so span placement is part of the build signal.
