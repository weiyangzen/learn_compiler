# Research: sources/rust/src/tools/clippy/tests/ui/manual_strip_fixable.rs
## Purpose
This Rust source is a Clippy UI test that checks manual prefix/suffix slicing after `starts_with` or `ends_with` and the suggested `strip_prefix`/`strip_suffix` replacement. It is scoped to `sources/rust/src/tools/clippy/tests/ui/manual_strip_fixable.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 19 lines and 2 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface: `manual_strip`, `uninlined_format_args`.
- Crate attributes/directives: `warn(clippy::manual_strip); allow(clippy::uninlined_format_args)`.
- Local definitions: fn `main`.
- Notable APIs are mostly primitive expressions and attributes rather than named library calls.

## Control Flow
- Execution is organized around fn `main`.
- `main` acts as a compiletest container for expressions; most values are discarded because the diagnostic shape is the test oracle.
- Diagnostic expectations are embedded beside the triggering statements with `2` `//~` marker(s), so source order matters.

## Dependencies
- uses only local fixture code plus Rust core/std/prelude APIs visible in the file.

## Integration Points
- Integrated as a Clippy UI fixture for `manual_strip`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- The filename indicates a rustfix/applicability path, so suggestion spans and machine-applicable rewrites are part of the contract.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/manual_strip_fixable.rs` to this document directly.

## Risks
- Changing expression structure, binding names, or comments can move `//~` annotations and invalidate diagnostic span expectations.
- Auto-fix fixtures are especially sensitive to suggestion applicability, whitespace, and side-effect preservation.

## Test/Build Signals
- The primary build signal is the Clippy UI comparison for `manual_strip` diagnostics at 2 annotated location(s).
