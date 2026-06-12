# Research: sources/rust/tests/ui/auto-traits/issue-83857-ub.rs

## Purpose
This diagnostic UI test exercises auto-trait derivation, negative impls, constituent types, and trait-object rules in `sources/rust/tests/ui/auto-traits/issue-83857-ub.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `generic`, `foo`, `main`, `Always`, `Foo`, `False`, `WithAssoc`, `Output`, `impl Send for Always<T, U>`, `impl Send for Foo<u32, U>`, `impl WithAssoc for T`, `impl WithAssoc for Foo<u32, ()>`.
Attributes and feature gates: No crate or item attributes are central beyond ordinary Rust syntax.

## Control Flow
Observed control-flow and semantic triggers: `trait implementations`, `generic/lifetime constraints`, `unsafe operations or unsafe attributes`, `loops and control-flow exits`.
Inline diagnostics/signals: `^ ERROR `Foo<T, U>` cannot be sent between threads safely`, `| ERROR `Foo<T, U>` cannot be sent between threads safely`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: No explicit UI-test directives are present; the file relies on default compile-test behavior.

## Integration Points
This file connects to stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; unsafe checking and edition-sensitive unsafe-attribute rules are relevant.

## Test/Build Signals
Signals visible from the source: 34 source lines; 0 `async` tokens; 0 `.await` tokens; 0 attribute lines; 3 inline diagnostic markers.
