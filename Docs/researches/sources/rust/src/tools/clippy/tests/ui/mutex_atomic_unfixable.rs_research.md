# Research: sources/rust/src/tools/clippy/tests/ui/mutex_atomic_unfixable.rs
## Purpose
This Rust source is a Clippy UI test that exercises the Clippy `mutex_atomic` lint through focused positive and negative UI cases for mutex atomic behavior. It is scoped to `sources/rust/src/tools/clippy/tests/ui/mutex_atomic_unfixable.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 14 lines and 1 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface: `mutex_atomic`, `mutex_integer`.
- Crate attributes/directives: `warn(clippy::mutex_atomic, clippy::mutex_integer)`.
- Local definitions: fn `issue13378`.
- Notable APIs and syntax under test: `Mutex`.

## Control Flow
- Execution is organized around fn `issue13378`.
- Diagnostic expectations are embedded beside the triggering statements with `1` `//~` marker(s), so source order matters.

## Dependencies
- uses explicit imports/crates: std::sync::Mutex.
- Compiletest directives present in the file: `//@no-rustfix`.

## Integration Points
- Integrated as a Clippy UI fixture for `mutex_atomic`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- The filename indicates a rustfix/applicability path, so suggestion spans and machine-applicable rewrites are part of the contract.
- The fixture deliberately avoids automatic rustfix for some cases; diagnostics must remain correct without promising unsafe rewrites.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/mutex_atomic_unfixable.rs` to this document directly.

## Risks
- Changing expression structure, binding names, or comments can move `//~` annotations and invalidate diagnostic span expectations.
- Auto-fix fixtures are especially sensitive to suggestion applicability, whitespace, and side-effect preservation.

## Test/Build Signals
- `no-rustfix`/unfixable status means diagnostics are checked without applying machine fixes.
- The primary build signal is the Clippy UI comparison for `mutex_atomic` diagnostics at 1 annotated location(s).
