# Research: sources/rust/tests/ui/attributes/dump_def_parents.rs

## Purpose
This diagnostic UI test exercises attribute parsing, placement, validation, expansion, or diagnostics in `sources/rust/tests/ui/attributes/dump_def_parents.rs`. It enables `rustc_attrs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `bar`, `foo`, `baz`, `inhibits_dump`, `qux`, `main`, `fn`, `N`.
Attributes and feature gates: `feature`, `rustc_dump_def_parents`.

## Control Flow
Observed control-flow and semantic triggers: `generic/lifetime constraints`, `compile-time constants or const generics`.
Inline diagnostics/signals: `^ ERROR: rustc_dump_def_parents: DefId`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `normalize-stderr: "DefId\(.+?\)" -> "DefId(..)"`.

## Integration Points
This file connects to nightly feature gating, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 35 source lines; 0 `async` tokens; 0 `.await` tokens; 2 attribute lines; 4 inline diagnostic markers.
