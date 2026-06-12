# Research: sources/rust/tests/ui/consts/auxiliary/external_macro.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `external macro`. It is scoped to `sources/rust/tests/ui/consts/auxiliary` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is governed by compiletest defaults and any adjacent stderr baselines. It enables unstable feature gate(s): `allow_internal_unstable`.

## Important APIs/Data Structures
- `const _` is declared in `const _: () = [()][!($test) as usize];`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- defines 1 named const item(s).

## Dependencies
- uses macro invocation `macro_rules!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- This file is an auxiliary crate consumed by a sibling UI test rather than a standalone user-facing test.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.
- Depends on unstable feature gates whose acceptance rules and diagnostics can shift.

## Test/Build Signals
- Compiletest directives/annotations observed: `#![feature(allow_internal_unstable)]`; `#[macro_export]`; `#[allow_internal_unstable(type_ascription)]`; `#[allow(dead_code)]`.
- Runtime or const-time assertions provide additional behavioral signal.
