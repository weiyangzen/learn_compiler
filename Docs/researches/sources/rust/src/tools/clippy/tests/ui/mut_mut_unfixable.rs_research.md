# Research: sources/rust/src/tools/clippy/tests/ui/mut_mut_unfixable.rs
## Purpose
This Rust source is a Clippy UI test that exercises the Clippy `mut_mut` lint through focused positive and negative UI cases for mut mut behavior. It is scoped to `sources/rust/src/tools/clippy/tests/ui/mut_mut_unfixable.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 43 lines and 6 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface: `mut_mut`, `no_effect`.
- Crate attributes/directives: `warn(clippy::mut_mut); allow(unused); expect(clippy::no_effect)`.
- Local definitions: fn `fun`, fn `main`.
- Notable APIs are mostly primitive expressions and attributes rather than named library calls.

## Control Flow
- Execution is organized around fn `fun`, fn `main`.
- `main` acts as a compiletest container for expressions; most values are discarded because the diagnostic shape is the test oracle.
- Diagnostic expectations are embedded beside the triggering statements with `6` `//~` marker(s), so source order matters.

## Dependencies
- uses only local fixture code plus Rust core/std/prelude APIs visible in the file.
- Compiletest directives present in the file: `//@no-rustfix`.

## Integration Points
- Integrated as a Clippy UI fixture for `mut_mut`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- The filename indicates a rustfix/applicability path, so suggestion spans and machine-applicable rewrites are part of the contract.
- The fixture deliberately avoids automatic rustfix for some cases; diagnostics must remain correct without promising unsafe rewrites.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/mut_mut_unfixable.rs` to this document directly.

## Risks
- Changing expression structure, binding names, or comments can move `//~` annotations and invalidate diagnostic span expectations.
- Auto-fix fixtures are especially sensitive to suggestion applicability, whitespace, and side-effect preservation.

## Test/Build Signals
- `no-rustfix`/unfixable status means diagnostics are checked without applying machine fixes.
- The primary build signal is the Clippy UI comparison for `mut_mut` diagnostics at 6 annotated location(s).
