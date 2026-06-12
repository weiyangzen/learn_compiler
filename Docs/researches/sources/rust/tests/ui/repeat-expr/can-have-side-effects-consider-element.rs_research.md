# Research: sources/rust/tests/ui/repeat-expr/can-have-side-effects-consider-element.rs

## Purpose
This negative UI test covers array repeat expression checking for `can have side effects consider element`. It checks how `[value; count]` handles const counts, Copy requirements, fallback/inference timing, side effects, and diagnostics for malformed repeat counts.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: fn `drop_repeat_in_arm_body`, fn `main`. Main semantic features: associated types/projections, array repeat expressions, name resolution and imports, return expression behavior. The source is small and purpose-built: 20 physical lines, 15 nonblank lines, 1 attribute/directive-style Rust attribute lines, and 1 inline diagnostic marker lines. Representative code fragments: `#![allow(unused)]`; `fn drop_repeat_in_arm_body() {`; `match () {`; `() => drop([0; 1]),`; `}`; `match () {`.

## Control Flow
The file uses `main` as the primary test entry point. A `match` expression drives branch-sensitive checking. Explicit `return` expressions are part of the diagnostic surface. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/repeat-expr` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/repeat-expr/can-have-side-effects-consider-element.rs`.

## Risks
Risk centers on delayed type inference for repeat counts and Copy/drop obligations; changes can accidentally force eager obligations, miss side effects, or alter diagnostics for non-usize counts. The file has 1 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: @ check-pass; #![allow(unused)]. Expected diagnostics include: `WARNING calls to std::mem::drop with a value that implements Copy does nothing`. Pass/build markers in the source are the strongest success signal.
