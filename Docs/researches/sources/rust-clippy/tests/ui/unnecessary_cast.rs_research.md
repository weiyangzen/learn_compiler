# Research: sources/rust-clippy/tests/ui/unnecessary_cast.rs

## Purpose

This broad UI test covers `clippy::unnecessary_cast` over primitives, raw pointers, type aliases, cfg-dependent libc-like aliases, literal casts, generics, macros, and fixable versus intentionally skipped cases.

## Important APIs/Data Structures

Primary lint surface: `clippy::unnecessary_cast`, `clippy::borrow_as_ptr`, `clippy::multiple_bound_locations`, `clippy::no_effect` and related diagnostics. Functions: `owo`, `uwu`, `getpid`, `getpid_SAFE_TRUTH`, `aaa`, `bbb`, `main`, `main`, and 46 more. Structs: `Mat`, `Out`, `Wrap`, `MethodWrap`, `X`, `Y`, `Receiver`. Traits: `PowLike`, `PowLikeSingleImpl`. Macros: `foo`, `bind_var`. Modules: `fake_libc`, `fixable`, `issue_16449_support`. Imports and extern crates include `extern_fake_libc`, `std::primitive::u32 as UnsignedThirtyTwoBitInteger`, `std::marker::PhantomData`, `std::ops::{Add, Mul}`, `self::issue_16449_support::*`, `self::issue_16449_support::*`, `self::issue_16449_support::*`, `self::issue_16449_support::*`, and 13 more.

## Control Flow

`main` drives the primary positive and negative examples; modules such as `fake_libc`, `fixable`, `issue_16449_support` isolate issue regressions and non-lint cases; macros `foo`, `bind_var` create expansion-boundary cases; match expressions cover branch-sensitive diagnostics; impl blocks check method, trait, and associated-item contexts. Expected diagnostics are encoded with 65 `//~` annotations.

## Dependencies

UI directives/features: `aux-build:extern_fake_libc.rs`. Code dependencies are local/std paths or listed extern crates: `extern_fake_libc`, `std::primitive::u32 as UnsignedThirtyTwoBitInteger`, `std::marker::PhantomData`, `std::ops::{Add, Mul}`, `self::issue_16449_support::*`, `self::issue_16449_support::*`, `self::issue_16449_support::*`, `self::issue_16449_support::*`, `self::issue_16449_support::*`, `self::issue_16449_support::*`, and 11 more.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unnecessary_cast.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

macro expansion and span ownership can change whether diagnostics are expected or rustfix-safe; unsafe code and raw pointers make automatic suggestions higher risk; the high number of expected diagnostics makes the file sensitive to diagnostic wording and span drift; negative examples are as important as lint hits and guard against false positives.

## Test/Build Signals

Important signals: auxiliary crate build; 65 expected diagnostic annotations. Most common expected diagnostics: `unnecessary_cast` (65). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
