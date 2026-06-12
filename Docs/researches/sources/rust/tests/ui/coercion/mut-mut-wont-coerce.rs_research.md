# Research: sources/rust/tests/ui/coercion/mut-mut-wont-coerce.rs

## Purpose
This source is a focused Rust UI regression for type coercion, unsizing, reborrow, and least-upper-bound behavior. It targets mut mut wont coerce, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `get_addr`, `deref`, `deref_mut`, `make_foo`, `main`, `out`. Types/traits: `Foo`, `SmartPtr`, `Target`. Impl blocks cover `SmartPtr<T>`, `Deref for SmartPtr<T>`, `DerefMut for SmartPtr<T>`. Compiler-facing constructs include `mutability-sensitive coercions`, `function item or pointer coercions`.

## Control Flow
The test enters through `main`; then lets expression typing attempt coercions at argument, return, assignment, array, or LUB sites; then expects 1 error annotation(s) and 0 warning annotation(s) to match rustc output.

## Dependencies
Imports: `std::ops::{Deref, DerefMut}`. Unsafe-sensitive code appears 2 time(s).

## Integration Points
This file integrates with Rust compiletest as a UI fixture for type coercion, unsizing, reborrow, and least-upper-bound behavior. Compiletest directives steer the harness with `dont-require-annotations: NOTE`. Coercion integration points include expected-type propagation, autoderef/autoref, unsizing, trait object normalization, and LUB computation.

## Risks
Expected diagnostics are span- and wording-sensitive; unrelated inference or suggestion changes can require `.stderr` updates. Coercion behavior is affected by expected-type propagation order and may change when inference fallback or trait object rules change.

## Test/Build Signals
Inline annotations request 1 error(s), 0 warning(s), and 1 note/help marker(s).
