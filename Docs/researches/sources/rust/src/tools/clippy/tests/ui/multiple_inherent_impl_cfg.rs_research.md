# Research: sources/rust/src/tools/clippy/tests/ui/multiple_inherent_impl_cfg.rs
## Purpose
This Rust source is a Clippy UI test that exercises the Clippy `multiple_inherent_impl` lint through focused positive and negative UI cases for multiple inherent impl behavior. It is scoped to `sources/rust/src/tools/clippy/tests/ui/multiple_inherent_impl_cfg.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 45 lines and 5 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface: `multiple_inherent_impl`.
- Crate attributes/directives: `deny(clippy::multiple_inherent_impl)`.
- Local definitions: struct `A`, struct `B`, struct `C`, fn `main`.
- Notable APIs are mostly primitive expressions and attributes rather than named library calls.

## Control Flow
- Execution is organized around fn `main`.
- Local types (struct `A`, struct `B`, struct `C`) provide receiver, trait, enum, or data-shape coverage for the lint.
- `main` acts as a compiletest container for expressions; most values are discarded because the diagnostic shape is the test oracle.
- Diagnostic expectations are embedded beside the triggering statements with `5` `//~` marker(s), so source order matters.

## Dependencies
- uses only local fixture code plus Rust core/std/prelude APIs visible in the file.
- Compiletest directives present in the file: `//@compile-flags: --cfg test`.

## Integration Points
- Integrated as a Clippy UI fixture for `multiple_inherent_impl`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/multiple_inherent_impl_cfg.rs` to this document directly.

## Risks
- Changing expression structure, binding names, or comments can move `//~` annotations and invalidate diagnostic span expectations.

## Test/Build Signals
- `compile-flags` directives alter the rustc/compiletest invocation and must be preserved when reproducing results.
- The primary build signal is the Clippy UI comparison for `multiple_inherent_impl` diagnostics at 5 annotated location(s).
