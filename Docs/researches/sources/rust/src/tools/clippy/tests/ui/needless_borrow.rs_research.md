# Research: sources/rust/src/tools/clippy/tests/ui/needless_borrow.rs
## Purpose
This Rust source is a Clippy UI test that checks redundant reference layers where autoderef/autoref or coercion already supplies the required type. It is scoped to `sources/rust/src/tools/clippy/tests/ui/needless_borrow.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 301 lines and 28 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface: `needless_borrow`, `uninlined_format_args`, `unnecessary_mut_passed`, `unnecessary_to_owned`, `unnecessary_literal_unwrap`, `needless_lifetimes`.
- Crate attributes/directives: `allow( unused, non_local_definitions, clippy::uninlined_format_args, clippy::unnecessary_mut_passed, clippy::unnecessary_to_owned, clippy::unnecessary_literal_unwrap, clippy::needless_lifetimes ); warn(clippy::needless_borrow)`.
- Local definitions: struct `S`, struct `Wrap`, struct `Foo`, trait `Foo`, trait `FooRef`, trait `Trait`, trait `X`, union `U`, fn `main`, fn `ref_mut_i32`, fn `foo`, fn `foo_ref`, fn `from`, fn `x`, fn `mut_ref`, fn `f`, fn `g`, fn `h`, and 8 more.
- Notable APIs and syntax under test: `String::new`, `unwrap_or`, `match`, `panic!`, `unsafe`, `Drop`, `Deref`, `DerefMut`.

## Control Flow
- Execution is organized around fn `main`, fn `ref_mut_i32`, fn `foo`, fn `foo_ref`, fn `from`, fn `x`, fn `mut_ref`, fn `f`, fn `g`, fn `h` and 8 more functions.
- Local types (struct `S`, struct `Wrap`, struct `Foo`, trait `Foo`, trait `FooRef`, trait `Trait`, trait `X`, union `U`) provide receiver, trait, enum, or data-shape coverage for the lint.
- `main` acts as a compiletest container for expressions; most values are discarded because the diagnostic shape is the test oracle.
- Branching and loop constructs are used to separate lint-triggering forms from documented false-positive guards.
- Inline comments mark negative controls that must continue compiling without this lint firing.
- Diagnostic expectations are embedded beside the triggering statements with `28` `//~` marker(s), so source order matters.

## Dependencies
- uses explicit imports/crates: std::mem::ManuallyDrop.

## Integration Points
- Integrated as a Clippy UI fixture for `needless_borrow`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/needless_borrow.rs` to this document directly.

## Risks
- Changing expression structure, binding names, or comments can move `//~` annotations and invalidate diagnostic span expectations.
- Unsafe blocks and transmute examples are intentional; simplification can change the lint boundary being tested.

## Test/Build Signals
- The primary build signal is the Clippy UI comparison for `needless_borrow` diagnostics at 28 annotated location(s).
