# Research: sources/rust/src/tools/clippy/tests/ui/map_clone.rs
## Purpose
This Rust source is a Clippy UI test that exercises the Clippy `map_clone` lint through focused positive and negative UI cases for map clone behavior. It is scoped to `sources/rust/src/tools/clippy/tests/ui/map_clone.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 162 lines and 15 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface: `map_clone`, `clone_on_copy`, `iter_cloned_collect`, `many_single_char_names`, `redundant_clone`, `redundant_closure`, `useless_asref`, `useless_vec` plus 1 more allowed/related lints.
- Crate attributes/directives: `warn(clippy::map_clone); allow( clippy::clone_on_copy, clippy::iter_cloned_collect, clippy::many_single_char_names, clippy::redundant_clone, clippy::redundant_closure, clippy::useless_asref, clippy::useless_vec, clippy::empty_loop )`.
- Local definitions: struct `Foo`, fn `main`.
- Notable APIs and syntax under test: `String::new`, `map`, `collect`, `clone`, `copied`, `cloned`, `Result`, `Option`.

## Control Flow
- Execution is organized around fn `main`.
- Local types (struct `Foo`) provide receiver, trait, enum, or data-shape coverage for the lint.
- `main` acts as a compiletest container for expressions; most values are discarded because the diagnostic shape is the test oracle.
- Branching and loop constructs are used to separate lint-triggering forms from documented false-positive guards.
- Inline comments mark negative controls that must continue compiling without this lint firing.
- Diagnostic expectations are embedded beside the triggering statements with `15` `//~` marker(s), so source order matters.

## Dependencies
- uses explicit imports/crates: std::rc::Rc, std::cell::RefCell, std::rc::{Rc, Weak as RcWeak}, std::sync::{Arc, Weak as ArcWeak}.

## Integration Points
- Integrated as a Clippy UI fixture for `map_clone`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/map_clone.rs` to this document directly.

## Risks
- Changing expression structure, binding names, or comments can move `//~` annotations and invalidate diagnostic span expectations.

## Test/Build Signals
- The primary build signal is the Clippy UI comparison for `map_clone` diagnostics at 15 annotated location(s).
