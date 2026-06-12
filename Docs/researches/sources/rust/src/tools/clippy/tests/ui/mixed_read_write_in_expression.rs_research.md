# Research: sources/rust/src/tools/clippy/tests/ui/mixed_read_write_in_expression.rs
## Purpose
This Rust source is a Clippy UI test that exercises the Clippy `mixed_read_write_in_expression` lint through focused positive and negative UI cases for mixed read write in expression behavior. It is scoped to `sources/rust/src/tools/clippy/tests/ui/mixed_read_write_in_expression.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 119 lines and 4 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface is inferred from the fixture name `mixed_read_write_in_expression` because no direct `clippy::...` crate attribute appears.
- Crate attributes/directives: `no crate-level lint attributes`.
- Local definitions: struct `Foo`, fn `main`, fn `issue_6925`.
- Notable APIs are mostly primitive expressions and attributes rather than named library calls.

## Control Flow
- Execution is organized around fn `main`, fn `issue_6925`.
- Local types (struct `Foo`) provide receiver, trait, enum, or data-shape coverage for the lint.
- `main` acts as a compiletest container for expressions; most values are discarded because the diagnostic shape is the test oracle.
- Branching and loop constructs are used to separate lint-triggering forms from documented false-positive guards.
- Diagnostic expectations are embedded beside the triggering statements with `4` `//~` marker(s), so source order matters.

## Dependencies
- uses only local fixture code plus Rust core/std/prelude APIs visible in the file.

## Integration Points
- Integrated as a Clippy UI fixture for `mixed_read_write_in_expression`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/mixed_read_write_in_expression.rs` to this document directly.

## Risks
- Changing expression structure, binding names, or comments can move `//~` annotations and invalidate diagnostic span expectations.

## Test/Build Signals
- The primary build signal is the Clippy UI comparison for `mixed_read_write_in_expression` diagnostics at 4 annotated location(s).
