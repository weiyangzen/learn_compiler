# Research: sources/rust-clippy/tests/ui/unsafe_removed_from_name.rs

## Purpose

This UI test targets `clippy::unsafe_removed_from_name` where imports or aliases hide `Unsafe` from item names, while allowing aliases that keep the unsafe cue.

## Important APIs/Data Structures

Primary lint surface: `clippy::unsafe_removed_from_name`. Functions: `main`. Structs: `Safe`, `Unsafe`. Traits: `UnsafeTrait`. Modules: `mod_with_some_unsafe_things`. Imports and extern crates include `std::cell::UnsafeCell as TotallySafeCell`, `std::cell::UnsafeCell as TotallySafeCellAgain`, `std::cell::RefCell as ProbablyNotUnsafe`, `std::cell::RefCell as RefCellThatCantBeUnsafe`, `std::cell::UnsafeCell as SuperDangerousUnsafeCell`, `std::cell::UnsafeCell as Dangerunsafe`, `std::cell::UnsafeCell as Bombsawayunsafe`, `mod_with_some_unsafe_things::Unsafe as LieAboutModSafety`, and 6 more.

## Control Flow

`main` drives the primary positive and negative examples; modules such as `mod_with_some_unsafe_things` isolate issue regressions and non-lint cases. Expected diagnostics are encoded with 6 `//~` annotations.

## Dependencies

Code dependencies are local/std paths or listed extern crates: `std::cell::UnsafeCell as TotallySafeCell`, `std::cell::UnsafeCell as TotallySafeCellAgain`, `std::cell::RefCell as ProbablyNotUnsafe`, `std::cell::RefCell as RefCellThatCantBeUnsafe`, `std::cell::UnsafeCell as SuperDangerousUnsafeCell`, `std::cell::UnsafeCell as Dangerunsafe`, `std::cell::UnsafeCell as Bombsawayunsafe`, `mod_with_some_unsafe_things::Unsafe as LieAboutModSafety`, `mod_with_some_unsafe_things::{Unsafe as A, Unsafe as B}`, `mod_with_some_unsafe_things::Safe as IPromiseItsSafeThisTime`, and 4 more.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unsafe_removed_from_name.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

unsafe code and raw pointers make automatic suggestions higher risk; negative examples are as important as lint hits and guard against false positives.

## Test/Build Signals

Important signals: 6 expected diagnostic annotations. Most common expected diagnostics: `unsafe_removed_from_name` (6). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
