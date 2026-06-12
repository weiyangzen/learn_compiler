# Research: sources/rust/src/tools/clippy/tests/ui/missing_fields_in_debug.rs
## Purpose
This Rust source is a Clippy UI test that exercises the Clippy `missing_fields_in_debug` lint through focused positive and negative UI cases for missing fields in debug behavior. It is scoped to `sources/rust/src/tools/clippy/tests/ui/missing_fields_in_debug.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 216 lines and 3 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface: `missing_fields_in_debug`.
- Crate attributes/directives: `allow(unused); warn(clippy::missing_fields_in_debug)`.
- Local definitions: struct `NamedStruct1Ignored`, struct `NamedStructMultipleIgnored`, struct `Unit`, struct `UnnamedStruct1Ignored`, struct `UnnamedStructMultipleIgnored`, struct `NamedStructNonExhaustive`, struct `MultiExprDebugImpl`, struct `DerivedStruct`, struct `Inner`, struct `HasInner`, struct `Foo`, struct `Wrapper`, struct `WithPD`, struct `InClosure`, fn `fmt`, fn `get`, fn `deref`, fn `main`.
- Notable APIs and syntax under test: `Deref`, `Result`.

## Control Flow
- Execution is organized around fn `fmt`, fn `get`, fn `deref`, fn `main`.
- Local types (struct `NamedStruct1Ignored`, struct `NamedStructMultipleIgnored`, struct `Unit`, struct `UnnamedStruct1Ignored`, struct `UnnamedStructMultipleIgnored`, struct `NamedStructNonExhaustive`, struct `MultiExprDebugImpl`, struct `DerivedStruct`, struct `Inner`, struct `HasInner` and 4 more) provide receiver, trait, enum, or data-shape coverage for the lint.
- `main` acts as a compiletest container for expressions; most values are discarded because the diagnostic shape is the test oracle.
- Branching and loop constructs are used to separate lint-triggering forms from documented false-positive guards.
- Diagnostic expectations are embedded beside the triggering statements with `3` `//~` marker(s), so source order matters.

## Dependencies
- uses explicit imports/crates: std::fmt, std::marker::PhantomData, std::ops::Deref, std::thread::LocalKey, super::*.

## Integration Points
- Integrated as a Clippy UI fixture for `missing_fields_in_debug`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/missing_fields_in_debug.rs` to this document directly.

## Risks
- Changing expression structure, binding names, or comments can move `//~` annotations and invalidate diagnostic span expectations.

## Test/Build Signals
- The primary build signal is the Clippy UI comparison for `missing_fields_in_debug` diagnostics at 3 annotated location(s).
