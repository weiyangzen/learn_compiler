# Research: sources/rust/tests/ui/auto-traits/assoc-ty.rs

## Purpose
This diagnostic UI test exercises auto-trait derivation, negative impls, constituent types, and trait-object rules in `sources/rust/tests/ui/auto-traits/assoc-ty.rs`. It enables `auto_traits`.

## Important APIs/Data Structures
Named items and implementation surfaces: `main`, `Trait`, `on`, `Output`, `mismatch`.
Attributes and feature gates: No crate or item attributes are central beyond ordinary Rust syntax.

## Control Flow
Observed control-flow and semantic triggers: The control path is minimal and exists mainly to trigger parsing or type-checking.
Inline diagnostics/signals: `^ ERROR auto traits are experimental and possibly buggy`, `| HELP add `#![feature(auto_traits)]` to the crate attributes to enable`, `^ ERROR auto traits cannot have associated items`, `| HELP remove the associated items`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `revisions: current next`, `[next] compile-flags: -Znext-solver`, `ignore-compare-mode-next-solver (explicit revisions)`.

## Integration Points
This file connects to nightly feature gating, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates.

## Test/Build Signals
Signals visible from the source: 22 source lines; 0 `async` tokens; 0 `.await` tokens; 0 attribute lines; 4 inline diagnostic markers.
