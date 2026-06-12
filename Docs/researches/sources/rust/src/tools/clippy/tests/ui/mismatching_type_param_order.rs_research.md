# Research: sources/rust/src/tools/clippy/tests/ui/mismatching_type_param_order.rs
## Purpose
This Rust source is a Clippy UI test that exercises the Clippy `mismatching_type_param_order` lint through focused positive and negative UI cases for mismatching type param order behavior. It is scoped to `sources/rust/src/tools/clippy/tests/ui/mismatching_type_param_order.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 75 lines and 10 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface: `mismatching_type_param_order`, `disallowed_names`, `needless_lifetimes`.
- Crate attributes/directives: `warn(clippy::mismatching_type_param_order); allow(clippy::disallowed_names, clippy::needless_lifetimes)`.
- Local definitions: struct `Foo`, struct `FooLifetime`, struct `Bar`, enum `FooEnum`, union `FooUnion`, fn `main`.
- Notable APIs and syntax under test: `match`.

## Control Flow
- Execution is organized around fn `main`.
- Local types (struct `Foo`, struct `FooLifetime`, struct `Bar`, enum `FooEnum`, union `FooUnion`) provide receiver, trait, enum, or data-shape coverage for the lint.
- `main` acts as a compiletest container for expressions; most values are discarded because the diagnostic shape is the test oracle.
- Branching and loop constructs are used to separate lint-triggering forms from documented false-positive guards.
- Inline comments mark negative controls that must continue compiling without this lint firing.
- Diagnostic expectations are embedded beside the triggering statements with `10` `//~` marker(s), so source order matters.

## Dependencies
- uses only local fixture code plus Rust core/std/prelude APIs visible in the file.

## Integration Points
- Integrated as a Clippy UI fixture for `mismatching_type_param_order`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/mismatching_type_param_order.rs` to this document directly.

## Risks
- Changing expression structure, binding names, or comments can move `//~` annotations and invalidate diagnostic span expectations.

## Test/Build Signals
- The primary build signal is the Clippy UI comparison for `mismatching_type_param_order` diagnostics at 10 annotated location(s).
