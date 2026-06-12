# Research: sources/rust/tests/ui/lazy-type-alias/leading-where-clause.rs
## Purpose
This UI test covers lazy type alias semantics, including expansion timing, generic constraints, inherent impl legality, predicates, and diagnostics. The file comment notes: Check that we *reject* leading where-clauses on lazy type aliases. It is expected to emit diagnostics annotated in the source.

## Important APIs/Data Structures
Top-level declarations include type `Leading0`, type `Leading1`, type `EmptyLeading0`, type `EmptyLeading1`. Relevant crate/item attributes include `feature(lazy_type_alias)`, `allow(incomplete_features)`, `crate_type = "lib"`.

Key declared items:
- `type Leading0`
- `type Leading1`
- `type EmptyLeading0`
- `type EmptyLeading1`

## Control Flow
The compiler harness processes item declarations directly; behavior is triggered during parsing, lowering, type checking, layout, or codegen as applicable. Alias definitions are expanded or normalized when used by functions, impls, bounds, or opaque return positions, which is the critical path under test. The source contains 2 inline expected diagnostic marker(s), so the negative path is part of the intended control flow.

## Dependencies
- `feature lazy_type_alias`

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to name resolution, type alias normalization, opaque type collection, trait solving, and well-formedness checks.

## Risks
- uses unstable feature gates, so parser/type-system changes can alter both behavior and diagnostics.
- diagnostic wording or span changes can break the UI expectation even when compiler behavior is still correct.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. Inline diagnostic markers: 2 total; samples: `~^ ERROR where clauses are not allowed before the type for type aliases`; `~^ ERROR where clauses are not allowed before the type for type aliases`. The file uses Rust UI annotation comments, so span placement is part of the build signal.
