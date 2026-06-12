# Research: sources/rust/tests/ui/lazy-type-alias/def-site-param-defaults-wf.rs
## Purpose
This UI test covers lazy type alias semantics, including expansion timing, generic constraints, inherent impl legality, predicates, and diagnostics. The file comment notes: ! Ensure that we check generic parameter defaults for well-formedness at the definition site. It is expected to emit diagnostics annotated in the source.

## Important APIs/Data Structures
Top-level declarations include type `Alias`, fn `main`. Relevant crate/item attributes include `feature(lazy_type_alias)`, `allow(incomplete_features)`.

Key declared items:
- `type Alias`
- `fn main`

## Control Flow
The test enters through `main`, constructing or referencing the declared items so the compiler must type-check, lay out, link, or diagnose them. Alias definitions are expanded or normalized when used by functions, impls, bounds, or opaque return positions, which is the critical path under test. The source contains 2 inline expected diagnostic marker(s), so the negative path is part of the intended control flow.

## Dependencies
- `feature lazy_type_alias`

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to name resolution, type alias normalization, opaque type collection, trait solving, and well-formedness checks.

## Risks
- uses unstable feature gates, so parser/type-system changes can alter both behavior and diagnostics.
- diagnostic wording or span changes can break the UI expectation even when compiler behavior is still correct.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. Inline diagnostic markers: 2 total; samples: `~^ ERROR attempt to compute `0_usize - 1_usize`, which would overflow`; `~| ERROR the size for values of type `str` cannot be known at compilation time`. The file uses Rust UI annotation comments, so span placement is part of the build signal.
