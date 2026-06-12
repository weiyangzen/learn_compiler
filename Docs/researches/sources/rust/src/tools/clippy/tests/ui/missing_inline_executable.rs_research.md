# Research: sources/rust/src/tools/clippy/tests/ui/missing_inline_executable.rs
## Purpose
This Rust source is a Clippy UI test that exercises the Clippy `missing_inline_in_public_items` lint through focused positive and negative UI cases for missing inline in public items behavior. It is scoped to `sources/rust/src/tools/clippy/tests/ui/missing_inline_executable.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 7 lines and 1 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface: `missing_inline_in_public_items`.
- Crate attributes/directives: `warn(clippy::missing_inline_in_public_items)`.
- Local definitions: fn `foo`, fn `main`.
- Notable APIs are mostly primitive expressions and attributes rather than named library calls.

## Control Flow
- Execution is organized around fn `foo`, fn `main`.
- `main` acts as a compiletest container for expressions; most values are discarded because the diagnostic shape is the test oracle.
- Diagnostic expectations are embedded beside the triggering statements with `1` `//~` marker(s), so source order matters.

## Dependencies
- uses only local fixture code plus Rust core/std/prelude APIs visible in the file.

## Integration Points
- Integrated as a Clippy UI fixture for `missing_inline_in_public_items`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/missing_inline_executable.rs` to this document directly.

## Risks
- Changing expression structure, binding names, or comments can move `//~` annotations and invalidate diagnostic span expectations.

## Test/Build Signals
- The primary build signal is the Clippy UI comparison for `missing_inline_in_public_items` diagnostics at 1 annotated location(s).
