# Research: sources/rust/src/tools/clippy/tests/ui/rc_mutex.rs
## Purpose
- This source is a focused Clippy UI coverage for `rc_mutex`. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 9 expects `rc_mutex` near `foo: Rc<Mutex<i32>>,`; line 28 expects `rc_mutex` near `fn test1<T>(foo: Rc<Mutex<T>>) {}`; line 31 expects `rc_mutex` near `fn test2(foo: Rc<Mutex<MyEnum>>) {}`; line 34 expects `rc_mutex` near `fn test3(foo: Rc<Mutex<SubT<usize>>>) {}`.

## Important APIs/Data Structures
- Primary lint surface: `rc_mutex`.
- Suppressed helper lints: `disallowed_names`.
- Imports and external crates: `use std::rc::Rc`, `use std::sync::Mutex`.
- Defined functions, types, constants, or macros include `test1`, `test2`, `test3`, `pub_test1`, `pub_test2`, `pub_test3`, `main`, `MyStructWithPrivItem`, `MyStructWithPubItem`, `SubT`, `MyEnum`.
- Important APIs and operations exercised include `test2`, `test3`, `pub_test2`, `pub_test3`, `main`.

## Control Flow
- Declares functions and initializers around `Rc`, `Arc`, `Weak`, buffers, and synchronization types to test ownership-container heuristics.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.

## Dependencies
- Rust dependencies are visible through imports: `use std::rc::Rc`, `use std::sync::Mutex`.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- External surface in this file is limited to `use std::rc::Rc`, `use std::sync::Mutex`.

## Risks
- The main risk is over-normalizing the fixture and removing positive or negative examples that pin a specific Clippy diagnostic boundary.
- Expected behavior is tied to ``rc_mutex``; lint renames or diagnostic wording changes require synchronized UI-output updates.

## Test/Build Signals
- Contains 4 `//~` expectation marker(s) for `rc_mutex`.
- Lint levels are declared in-file, so compiletest can run the fixture without relying on global lint configuration.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

