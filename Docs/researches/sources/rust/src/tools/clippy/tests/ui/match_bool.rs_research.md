# Research: sources/rust/src/tools/clippy/tests/ui/match_bool.rs
## Purpose
This Rust source is a Clippy UI test that exercises the Clippy `match_bool` lint through focused positive and negative UI cases for match bool behavior. It is scoped to `sources/rust/src/tools/clippy/tests/ui/match_bool.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 145 lines and 14 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface: `match_bool`, `nonminimal_bool`, `eq_op`.
- Crate attributes/directives: `deny(clippy::match_bool); allow(clippy::nonminimal_bool, clippy::eq_op)`.
- Local definitions: fn `match_bool`, fn `issue14099`, fn `issue15351`, fn `wrongly_unmangled_macros`, fn `main`, macro `test_expr`.
- Notable APIs and syntax under test: `match`, `min`.

## Control Flow
- Execution is organized around fn `match_bool`, fn `issue14099`, fn `issue15351`, fn `wrongly_unmangled_macros`, fn `main`.
- Local types (macro `test_expr`) provide receiver, trait, enum, or data-shape coverage for the lint.
- `main` acts as a compiletest container for expressions; most values are discarded because the diagnostic shape is the test oracle.
- Branching and loop constructs are used to separate lint-triggering forms from documented false-positive guards.
- Inline comments mark negative controls that must continue compiling without this lint firing.
- Diagnostic expectations are embedded beside the triggering statements with `14` `//~` marker(s), so source order matters.

## Dependencies
- uses only local fixture code plus Rust core/std/prelude APIs visible in the file.

## Integration Points
- Integrated as a Clippy UI fixture for `match_bool`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/match_bool.rs` to this document directly.

## Risks
- Changing expression structure, binding names, or comments can move `//~` annotations and invalidate diagnostic span expectations.
- Macro expansion cases are sensitive to whether Clippy reports at the call site or inside expanded code.

## Test/Build Signals
- The primary build signal is the Clippy UI comparison for `match_bool` diagnostics at 14 annotated location(s).
