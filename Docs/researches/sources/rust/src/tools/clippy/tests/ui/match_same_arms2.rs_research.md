# Research: sources/rust/src/tools/clippy/tests/ui/match_same_arms2.rs
## Purpose
This Rust source is a Clippy UI test that checks match expressions with duplicate arm bodies while preserving guards, bindings, and exhaustiveness. It is scoped to `sources/rust/src/tools/clippy/tests/ui/match_same_arms2.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 322 lines and 16 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface: `match_same_arms`, `disallowed_names`, `diverging_sub_expression`, `uninlined_format_args`, `match_single_binding`, `match_like_matches_macro`.
- Crate attributes/directives: `warn(clippy::match_same_arms); allow( clippy::disallowed_names, clippy::diverging_sub_expression, clippy::uninlined_format_args, clippy::match_single_binding, clippy::match_like_matches_macro )`.
- Local definitions: struct `Bar`, enum `E`, enum `Foo`, enum `MaybeStaticStr`, fn `bar`, fn `foo`, fn `match_same_arms`, fn `match_expr_like_matches_macro_priority`, fn `main`, fn `get`, fn `lint_levels`, macro `empty`.
- Notable APIs and syntax under test: `match`, `unreachable!`, `todo!`, `Result`.

## Control Flow
- Execution is organized around fn `bar`, fn `foo`, fn `match_same_arms`, fn `match_expr_like_matches_macro_priority`, fn `main`, fn `get`, fn `lint_levels`.
- Local types (struct `Bar`, enum `E`, enum `Foo`, enum `MaybeStaticStr`, macro `empty`) provide receiver, trait, enum, or data-shape coverage for the lint.
- `main` acts as a compiletest container for expressions; most values are discarded because the diagnostic shape is the test oracle.
- Branching and loop constructs are used to separate lint-triggering forms from documented false-positive guards.
- Inline comments mark negative controls that must continue compiling without this lint firing.
- Diagnostic expectations are embedded beside the triggering statements with `16` `//~` marker(s), so source order matters.

## Dependencies
- uses only local fixture code plus Rust core/std/prelude APIs visible in the file.

## Integration Points
- Integrated as a Clippy UI fixture for `match_same_arms`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/match_same_arms2.rs` to this document directly.

## Risks
- Changing expression structure, binding names, or comments can move `//~` annotations and invalidate diagnostic span expectations.
- Macro expansion cases are sensitive to whether Clippy reports at the call site or inside expanded code.

## Test/Build Signals
- The primary build signal is the Clippy UI comparison for `match_same_arms` diagnostics at 16 annotated location(s).
