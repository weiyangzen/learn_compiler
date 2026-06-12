# Research: sources/rust/src/tools/clippy/tests/ui/multiple_bound_locations.rs
## Purpose
This Rust source is a Clippy UI test that exercises the Clippy `multiple_bound_locations` lint through focused positive and negative UI cases for multiple bound locations behavior. It is scoped to `sources/rust/src/tools/clippy/tests/ui/multiple_bound_locations.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 61 lines and 6 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface: `multiple_bound_locations`.
- Crate attributes/directives: `warn(clippy::multiple_bound_locations)`.
- Local definitions: struct `B`, struct `C`, fn `ty`, fn `lifetime`, fn `ty_pred`, fn `foo`, fn `main`.
- Notable APIs and syntax under test: `todo!`.

## Control Flow
- Execution is organized around fn `ty`, fn `lifetime`, fn `ty_pred`, fn `foo`, fn `main`.
- Local types (struct `B`, struct `C`) provide receiver, trait, enum, or data-shape coverage for the lint.
- `main` acts as a compiletest container for expressions; most values are discarded because the diagnostic shape is the test oracle.
- Diagnostic expectations are embedded beside the triggering statements with `6` `//~` marker(s), so source order matters.

## Dependencies
- uses only local fixture code plus Rust core/std/prelude APIs visible in the file.

## Integration Points
- Integrated as a Clippy UI fixture for `multiple_bound_locations`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/multiple_bound_locations.rs` to this document directly.

## Risks
- Changing expression structure, binding names, or comments can move `//~` annotations and invalidate diagnostic span expectations.

## Test/Build Signals
- The primary build signal is the Clippy UI comparison for `multiple_bound_locations` diagnostics at 6 annotated location(s).
