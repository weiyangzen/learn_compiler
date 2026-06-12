# Research: sources/rust/tests/ui/intrinsics/panic-uninitialized-zeroed.rs

## Purpose

`sources/rust/tests/ui/intrinsics/panic-uninitialized-zeroed.rs` is a passing UI test in the Rust compiler UI suite focused on compiler intrinsic typing, stability, and codegen contracts. Its purpose is to lock down parser, resolver, type-checker, lint, or diagnostic behavior for the scenario named by `panic-uninitialized-zeroed.rs`.

## Important APIs and Data Structures

- External crate entries: `libc`.
- Import/re-export forms under test: `std::{ mem::{self, MaybeUninit, ManuallyDrop}, ptr::NonNull, num, }`, `std::{panic, env, process}`.
- Named types and traits: `Foo`, `ZeroSized`, `Bar`, `OneVariant`, `OneVariant_NonZero`, `OneVariant_Ref`, `NoNullVariant`, `LR`, `LR_NonZero`, `ZeroIsValid`.
- Impl blocks exercise receiver, trait, or coherence resolution for `(FnOnce() -> T) + 'static, msg: &str)`.
- Functions and entry points include `test_panic_msg`, `test_panic_msg_only_if_strict`, `main`.
- Constants/statics include `i32`, `dyn`.

## Control Flow

Compilation starts from the crate root and, for run-pass tests, `main` executes the constructed expressions or assertions after name resolution and type checking succeed. Name resolution walks extern prelude entries, `extern crate` aliases, nested `use` trees, glob imports, and local module scopes before diagnostics or lint checks are emitted.

## Dependencies

- The source names external crates or built-in crates such as `libc`.
- It depends on standard library paths and prelude behavior.
- It depends on `core` path resolution and lang/prelude availability.

## Integration Points

The report target integrates with Rust’s `tests/ui` compiletest harness as a passing UI test. Compiler subsystems touched include parsing/attribute handling, macro expansion when present, name resolution, type checking, lints, and diagnostic rendering.

## Risks

- Behavior is intentionally narrow: small edits can change the compiler intrinsic typing, stability, and codegen contracts regression signal or invalidate expected diagnostics.
- Import ordering, glob ambiguity, extern-prelude shadowing, and privacy are sensitive to resolver implementation details.
- Unsafe or intrinsic examples may compile while still depending on strict type-size, ABI, stability, or const-eval rules.

## Test and Build Signals

- Primary signal: compiletest should classify this as a passing UI test and compare any expected diagnostics/output for `sources/rust/tests/ui/intrinsics/panic-uninitialized-zeroed.rs`.
- Revision matrix: `revisions: default strict`.
- A successful run/check/build without stderr drift is the expected outcome.
