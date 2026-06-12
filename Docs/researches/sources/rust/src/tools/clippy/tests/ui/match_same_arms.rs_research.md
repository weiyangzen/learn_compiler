# Research: sources/rust/src/tools/clippy/tests/ui/match_same_arms.rs
## Purpose
This Rust source is a Clippy UI test that checks match expressions with duplicate arm bodies while preserving guards, bindings, and exhaustiveness. It is scoped to `sources/rust/src/tools/clippy/tests/ui/match_same_arms.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 184 lines and 7 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface: `match_same_arms`, `manual_range_patterns`.
- Crate attributes/directives: `allow(clippy::manual_range_patterns); warn(clippy::match_same_arms)`.
- Local definitions: enum `Abc`, enum `CommandInfo`, trait `Foo`, fn `match_same_arms`, fn `name`, fn `main`, fn `issue16678`, fn `wrapper`, fn `issue16698`, macro `m`, macro `foo`, macro `bar`.
- Notable APIs and syntax under test: `match`, `Option`.

## Control Flow
- Execution is organized around fn `match_same_arms`, fn `name`, fn `main`, fn `issue16678`, fn `wrapper`, fn `issue16698`.
- Local types (enum `Abc`, enum `CommandInfo`, trait `Foo`, macro `m`, macro `foo`, macro `bar`) provide receiver, trait, enum, or data-shape coverage for the lint.
- `main` acts as a compiletest container for expressions; most values are discarded because the diagnostic shape is the test oracle.
- Branching and loop constructs are used to separate lint-triggering forms from documented false-positive guards.
- Diagnostic expectations are embedded beside the triggering statements with `7` `//~` marker(s), so source order matters.

## Dependencies
- uses only local fixture code plus Rust core/std/prelude APIs visible in the file.

## Integration Points
- Integrated as a Clippy UI fixture for `match_same_arms`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/match_same_arms.rs` to this document directly.

## Risks
- Changing expression structure, binding names, or comments can move `//~` annotations and invalidate diagnostic span expectations.
- Macro expansion cases are sensitive to whether Clippy reports at the call site or inside expanded code.

## Test/Build Signals
- The primary build signal is the Clippy UI comparison for `match_same_arms` diagnostics at 7 annotated location(s).
