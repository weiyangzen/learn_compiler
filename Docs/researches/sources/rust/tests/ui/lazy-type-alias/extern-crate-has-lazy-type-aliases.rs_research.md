# Research: sources/rust/tests/ui/lazy-type-alias/extern-crate-has-lazy-type-aliases.rs
## Purpose
This UI test covers lazy type alias semantics, including expansion timing, generic constraints, inherent impl legality, predicates, and diagnostics. The file comment notes: Test that we treat lazy type aliases from external crates as lazy independently of whether the local crate enables `lazy_type_alias` or not.

## Important APIs/Data Structures
Top-level declarations include fn `main`. Relevant crate/item attributes include `cfg_attr(
    locally_lazy,
    feature(lazy_type_alias),
    allow(incomplete_features)
)`.

Key declared items:
- `fn main`

## Control Flow
The test enters through `main`, constructing or referencing the declared items so the compiler must type-check, lay out, link, or diagnose them. Alias definitions are expanded or normalized when used by functions, impls, bounds, or opaque return positions, which is the critical path under test.

## Dependencies
- No explicit `use`, `extern crate`, `aux-build`, or feature dependency was found in this source file.

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to name resolution, type alias normalization, opaque type collection, trait solving, and well-formedness checks.

## Risks
- uses unstable feature gates, so parser/type-system changes can alter both behavior and diagnostics.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. No inline `ERROR` markers were found in the listed source, suggesting a pass-style test or diagnostics captured externally by harness mode. The file uses Rust UI annotation comments, so span placement is part of the build signal.
