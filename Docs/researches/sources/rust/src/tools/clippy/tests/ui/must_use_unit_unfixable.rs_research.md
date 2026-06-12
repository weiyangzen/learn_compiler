# Research: sources/rust/src/tools/clippy/tests/ui/must_use_unit_unfixable.rs
## Purpose
This Rust source is a Clippy UI test that exercises the Clippy `must_use_unit_unfixable` lint through focused positive and negative UI cases for must use unit unfixable behavior. It is scoped to `sources/rust/src/tools/clippy/tests/ui/must_use_unit_unfixable.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 10 lines and 2 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface is inferred from the fixture name `must_use_unit_unfixable` because no direct `clippy::...` crate attribute appears.
- Crate attributes/directives: `no crate-level lint attributes`.
- Local definitions: fn `issue_12320`, fn `issue_12320_2`, fn `main`.
- Notable APIs are mostly primitive expressions and attributes rather than named library calls.

## Control Flow
- Execution is organized around fn `issue_12320`, fn `issue_12320_2`, fn `main`.
- `main` acts as a compiletest container for expressions; most values are discarded because the diagnostic shape is the test oracle.
- Diagnostic expectations are embedded beside the triggering statements with `2` `//~` marker(s), so source order matters.

## Dependencies
- uses only local fixture code plus Rust core/std/prelude APIs visible in the file.

## Integration Points
- Integrated as a Clippy UI fixture for `must_use_unit_unfixable`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- The filename indicates a rustfix/applicability path, so suggestion spans and machine-applicable rewrites are part of the contract.
- The fixture deliberately avoids automatic rustfix for some cases; diagnostics must remain correct without promising unsafe rewrites.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/must_use_unit_unfixable.rs` to this document directly.

## Risks
- Changing expression structure, binding names, or comments can move `//~` annotations and invalidate diagnostic span expectations.
- Auto-fix fixtures are especially sensitive to suggestion applicability, whitespace, and side-effect preservation.

## Test/Build Signals
- `no-rustfix`/unfixable status means diagnostics are checked without applying machine fixes.
- The primary build signal is the Clippy UI comparison for `must_use_unit_unfixable` diagnostics at 2 annotated location(s).
