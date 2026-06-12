# Research: sources/rust/src/tools/clippy/tests/ui/manual_take_nostd.rs
## Purpose
This Rust source is a Clippy UI test that checks `mem::replace`-style option/default extraction patterns that should use `mem::take` when available. It is scoped to `sources/rust/src/tools/clippy/tests/ui/manual_take_nostd.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 23 lines and 2 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface: `manual_take`.
- Crate attributes/directives: `no_std; warn(clippy::manual_take)`.
- Local definitions: fn `manual_mem_take_should_reference_core`.
- Notable APIs and syntax under test: `take`.

## Control Flow
- Execution is organized around fn `manual_mem_take_should_reference_core`.
- Diagnostic expectations are embedded beside the triggering statements with `2` `//~` marker(s), so source order matters.

## Dependencies
- compiled as `no_std`.

## Integration Points
- Integrated as a Clippy UI fixture for `manual_take`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- The no-std setup verifies the lint routes suggestions through `core`/available APIs rather than assuming `std`.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/manual_take_nostd.rs` to this document directly.

## Risks
- Changing expression structure, binding names, or comments can move `//~` annotations and invalidate diagnostic span expectations.
- Environment attributes constrain available paths; replacing `core` with `std` or adding prelude assumptions can break the fixture.

## Test/Build Signals
- The primary build signal is the Clippy UI comparison for `manual_take` diagnostics at 2 annotated location(s).
