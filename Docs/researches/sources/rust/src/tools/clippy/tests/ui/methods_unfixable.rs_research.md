# Research: sources/rust/src/tools/clippy/tests/ui/methods_unfixable.rs
## Purpose
This Rust source is a Clippy UI test that exercises the Clippy `filter_next` lint through focused positive and negative UI cases for filter next behavior. It is scoped to `sources/rust/src/tools/clippy/tests/ui/methods_unfixable.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 10 lines and 1 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface: `filter_next`.
- Crate attributes/directives: `warn(clippy::filter_next)`.
- Local definitions: fn `main`, fn `issue10029`.
- Notable APIs and syntax under test: `next`.

## Control Flow
- Execution is organized around fn `main`, fn `issue10029`.
- `main` acts as a compiletest container for expressions; most values are discarded because the diagnostic shape is the test oracle.
- Diagnostic expectations are embedded beside the triggering statements with `1` `//~` marker(s), so source order matters.

## Dependencies
- uses only local fixture code plus Rust core/std/prelude APIs visible in the file.
- Compiletest directives present in the file: `//@no-rustfix`.

## Integration Points
- Integrated as a Clippy UI fixture for `filter_next`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- The filename indicates a rustfix/applicability path, so suggestion spans and machine-applicable rewrites are part of the contract.
- The fixture deliberately avoids automatic rustfix for some cases; diagnostics must remain correct without promising unsafe rewrites.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/methods_unfixable.rs` to this document directly.

## Risks
- Changing expression structure, binding names, or comments can move `//~` annotations and invalidate diagnostic span expectations.
- Auto-fix fixtures are especially sensitive to suggestion applicability, whitespace, and side-effect preservation.

## Test/Build Signals
- `no-rustfix`/unfixable status means diagnostics are checked without applying machine fixes.
- The primary build signal is the Clippy UI comparison for `filter_next` diagnostics at 1 annotated location(s).
