# Research: sources/rust/tests/ui/feature-gates/stmt_expr_attrs_no_feature.rs

## Purpose
This UI test covers feature-gate enforcement and unstable-language diagnostics for `stmt_expr_attrs_no_feature`, usually by compiling a focused crate that should either pass under selected flags or emit stable gate diagnostics.

## Important APIs and Data Structures
structs: Foo, Joyce, Walky; enums: Mike; traits: Bar; impls: Foo; functions: b, main, a, c, j, d, and 8 more; macros: stmt_mac, item_mac; statics: X, Y; attributes: feature(rustc_attrs), cfg(false), cfg(not(FALSE)), cfg_attr(not(FALSE), cfg(false)), cfg_attr(not(FALSE), cfg(not(FALSE)))

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; pattern matching participates in the checked behavior; inline diagnostic comments identify the intended failure points

## Dependencies
foreign ABI blocks C

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/stmt_expr_attrs_no_feature.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/stmt_expr_attrs_no_feature.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; target ABI or linker differences can affect portability of the scenario; cfg and target filtering must stay aligned with supported platforms

## Test and Build Signals
expected diagnostics are encoded inline (9 diagnostic marker(s))

Feature attributes under test or enabled for setup: rustc_attrs

Representative diagnostic markers: //~ ERROR attributes on expressions are experimental
