# Research: sources/rust/src/tools/clippy/tests/ui/unsafe_removed_from_name.rs

## Purpose
Clippy UI regression fixture for `unsafe_removed_from_name` with supporting coverage for `unused_imports`, `dead_code`. The file is 50 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `unsafe_removed_from_name`, `unused_imports`, `dead_code`.
- Crate attributes/directives include: `allow(unused_imports)`, `allow(dead_code)`, `warn(clippy::unsafe_removed_from_name)`.
- Functions: `main`.
- Types and traits: `Safe`, `Unsafe`, `UnsafeTrait`.
- Modules/macros: `mod_with_some_unsafe_things`.

## Control flow
`main` acts as the compile-time driver that instantiates lint-positive and lint-negative examples; modules `mod_with_some_unsafe_things` group issue regressions or special environments.

## Dependencies
This file depends on the following in-file imports, extern crates, or compiletest aux builds:
- `std::cell::UnsafeCell as TotallySafeCell`
- `std::cell::UnsafeCell as TotallySafeCellAgain`
- `std::cell::RefCell as ProbablyNotUnsafe`
- `std::cell::RefCell as RefCellThatCantBeUnsafe`
- `std::cell::UnsafeCell as SuperDangerousUnsafeCell`
- `std::cell::UnsafeCell as Dangerunsafe`
- `std::cell::UnsafeCell as Bombsawayunsafe`
- `mod_with_some_unsafe_things::Unsafe as LieAboutModSafety`
- `mod_with_some_unsafe_things::{Unsafe as A, Unsafe as B}`
- `mod_with_some_unsafe_things::Safe as IPromiseItsSafeThisTime`
- `mod_with_some_unsafe_things::Unsafe as SuperUnsafeModThing`
- `mod_with_some_unsafe_things::Unsafe as SuperSafeThing`
- ... 2 additional entries in the file

## Integration points
- Integrated through Clippy's UI compiletest suite under `src/tools/clippy/tests/ui`.
- The `#![warn]`, `#![deny]`, `#![allow]`, and `//~` annotations define the expected lint surface and diagnostic locations.

## Risks
- Unsafe-code examples must preserve safety-comment/doc placement and should not be simplified away.

## Test/build signals
- Expected diagnostics are encoded with 6 `//~` annotations.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
