# Research: sources/rust/tests/ui/lazy-type-alias/implied-outlives-bounds.rs
## Purpose
This UI test covers lazy type alias semantics, including expansion timing, generic constraints, inherent impl legality, predicates, and diagnostics. The file comment notes: Check that we imply outlives-bounds on lazy type aliases.

## Important APIs/Data Structures
Top-level declarations include type `TypeOutlives`, type `RegionOutlives`, struct `Outer0`, type `ExplicitTypeOutlives`, type `Outer1`, fn `env0`, fn `env1`, fn `env2`, fn `env3`, fn `main`. Relevant crate/item attributes include `feature(lazy_type_alias)`, `allow(incomplete_features)`, `cfg(neg)`, `cfg(neg)`, `cfg(neg)`, `cfg(neg)`.

Key declared items:
- `type TypeOutlives`
- `type RegionOutlives`
- `struct Outer0`
- `type ExplicitTypeOutlives`
- `type Outer1`
- `fn env0`
- `fn env1`
- `fn env2`
- `fn env3`
- `fn main`

## Control Flow
The test enters through `main`, constructing or referencing the declared items so the compiler must type-check, lay out, link, or diagnose them. Alias definitions are expanded or normalized when used by functions, impls, bounds, or opaque return positions, which is the critical path under test.

## Dependencies
- `feature lazy_type_alias`

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to name resolution, type alias normalization, opaque type collection, trait solving, and well-formedness checks.

## Risks
- uses unstable feature gates, so parser/type-system changes can alter both behavior and diagnostics.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. No inline `ERROR` markers were found in the listed source, suggesting a pass-style test or diagnostics captured externally by harness mode. The file uses Rust UI annotation comments, so span placement is part of the build signal.
