# Research: sources/rust/tests/ui/attributes/collapse-debuginfo-invalid.rs

## Purpose
This diagnostic UI test exercises attribute parsing, placement, validation, expansion, or diagnostics in `sources/rust/tests/ui/attributes/collapse-debuginfo-invalid.rs`. It enables `stmt_expr_attributes, type_alias_impl_trait`.

## Important APIs/Data Structures
Named items and implementation surfaces: `foo`, `constraining`, `bar`, `main`, `Bar`, `Foo`, `Foobar`, `Map`, `AFoobar`, `BAR`, `FOO`, `finally`; plus 2 more.
Attributes and feature gates: `feature`, `no_std`, `collapse_debuginfo`, `define_opaque`.

## Control Flow
Observed control-flow and semantic triggers: `trait implementations`, `macros or macro expansion`, `loops and control-flow exits`, `compile-time constants or const generics`.
Inline diagnostics/signals: `^ ERROR `#[collapse_debuginfo]` attribute cannot be used on`.

## Dependencies
Imports and external crates: `std::collections::HashMap`, `std`.
Compile-test directives: No explicit UI-test directives are present; the file relies on default compile-test behavior.

## Integration Points
This file connects to cross-crate linkage through `extern crate`, nightly feature gating, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 110 source lines; 0 `async` tokens; 0 `.await` tokens; 25 attribute lines; 22 inline diagnostic markers.
