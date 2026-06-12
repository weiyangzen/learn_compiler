# Research: sources/rust-clippy/tests/ui/map_identity.rs
## Purpose
This listed Clippy UI source is a focused regression test for identity closures and constructors passed to `map`. It is 183 lines long and exercises `map_identity` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `map_identity`.
- Top-level functions include `main`, `issue7189`, `not_identity`, `issue11764`, `issue13904`, `issue15198`, `structs`, `tuple_structs`.
- Structs: `Foo`, `Foo2`, `Bar`, `Bar2`.
- Modules: `foo`.
- The examples rely on method calls such as `by_ref`, `clone`, `collect`, `copied`, `into_iter`, `iter`, `map`, `map_err`, and 2 more and associated calls such as `foo::Foo2`.

## Control Flow
The test entry point is `main`, which sequences independent lint examples so the UI harness can compare all emitted diagnostics in one compile. It deliberately covers loop constructs, branching and pattern matching so the lint is tested across different HIR shapes. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![warn(clippy::map_identity)]`
- `#![allow(clippy::needless_return, clippy::disallowed_names)]`
Harness directives declared in the file:
- `//@require-annotations-for-level: ERROR`
Imports/extern crates used by the examples:
- `use foo::{Foo, Foo2};`

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/map_identity.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. The harness directives alter that integration by requesting auxiliary crates, rustfix behavior, compile mode, or feature handling as declared above. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- The main risk is over-broad lint matching: negative examples in the same file document cases that must stay silent.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- Harness directive `//@require-annotations-for-level: ERROR`
- Inline `//~` annotations assert 26 expected diagnostic marker(s), primarily for `map_identity`.
- Local declaration count: 13 parsed declarations and 26 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
