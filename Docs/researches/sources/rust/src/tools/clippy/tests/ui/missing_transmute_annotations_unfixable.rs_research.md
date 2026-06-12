# Research: sources/rust/src/tools/clippy/tests/ui/missing_transmute_annotations_unfixable.rs
## Purpose
This Rust source is a Clippy UI test that exercises the Clippy `missing_transmute_annotations_unfixable` lint through focused positive and negative UI cases for missing transmute annotations unfixable behavior. It is scoped to `sources/rust/src/tools/clippy/tests/ui/missing_transmute_annotations_unfixable.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 30 lines and 4 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface is inferred from the fixture name `missing_transmute_annotations_unfixable` because no direct `clippy::...` crate attribute appears.
- Crate attributes/directives: `no crate-level lint attributes`.
- Local definitions: fn `issue14984`, fn `e`, fn `x`, fn `y`, fn `a`.
- Notable APIs and syntax under test: `transmute`, `unsafe`.

## Control Flow
- Execution is organized around fn `issue14984`, fn `e`, fn `x`, fn `y`, fn `a`.
- Diagnostic expectations are embedded beside the triggering statements with `4` `//~` marker(s), so source order matters.

## Dependencies
- uses only local fixture code plus Rust core/std/prelude APIs visible in the file.
- Compiletest directives present in the file: `//@no-rustfix`.

## Integration Points
- Integrated as a Clippy UI fixture for `missing_transmute_annotations_unfixable`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- The filename indicates a rustfix/applicability path, so suggestion spans and machine-applicable rewrites are part of the contract.
- The fixture deliberately avoids automatic rustfix for some cases; diagnostics must remain correct without promising unsafe rewrites.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/missing_transmute_annotations_unfixable.rs` to this document directly.

## Risks
- Changing expression structure, binding names, or comments can move `//~` annotations and invalidate diagnostic span expectations.
- Unsafe blocks and transmute examples are intentional; simplification can change the lint boundary being tested.
- Auto-fix fixtures are especially sensitive to suggestion applicability, whitespace, and side-effect preservation.

## Test/Build Signals
- `no-rustfix`/unfixable status means diagnostics are checked without applying machine fixes.
- The primary build signal is the Clippy UI comparison for `missing_transmute_annotations_unfixable` diagnostics at 4 annotated location(s).
