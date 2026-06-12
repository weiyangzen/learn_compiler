# Research: sources/rust/src/tools/clippy/tests/ui/manual_strip.rs
## Purpose
This Rust source is a Clippy UI test that checks manual prefix/suffix slicing after `starts_with` or `ends_with` and the suggested `strip_prefix`/`strip_suffix` replacement. It is scoped to `sources/rust/src/tools/clippy/tests/ui/manual_strip.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 112 lines and 10 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface: `manual_strip`.
- Crate attributes/directives: `warn(clippy::manual_strip)`.
- Local definitions: fn `main`, fn `msrv_1_44`, fn `msrv_1_45`.
- Notable APIs are mostly primitive expressions and attributes rather than named library calls.

## Control Flow
- Execution is organized around fn `main`, fn `msrv_1_44`, fn `msrv_1_45`.
- `main` acts as a compiletest container for expressions; most values are discarded because the diagnostic shape is the test oracle.
- Inline comments mark negative controls that must continue compiling without this lint firing.
- Diagnostic expectations are embedded beside the triggering statements with `10` `//~` marker(s), so source order matters.

## Dependencies
- uses only local fixture code plus Rust core/std/prelude APIs visible in the file.
- Compiletest directives present in the file: `//@no-rustfix`.

## Integration Points
- Integrated as a Clippy UI fixture for `manual_strip`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- The fixture deliberately avoids automatic rustfix for some cases; diagnostics must remain correct without promising unsafe rewrites.
- MSRV attributes in the fixture are integration points with Clippy version-gating logic.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/manual_strip.rs` to this document directly.

## Risks
- Changing expression structure, binding names, or comments can move `//~` annotations and invalidate diagnostic span expectations.
- MSRV-gated examples must preserve the exact version thresholds or the expected lint/no-lint split changes.

## Test/Build Signals
- `no-rustfix`/unfixable status means diagnostics are checked without applying machine fixes.
- The primary build signal is the Clippy UI comparison for `manual_strip` diagnostics at 10 annotated location(s).
