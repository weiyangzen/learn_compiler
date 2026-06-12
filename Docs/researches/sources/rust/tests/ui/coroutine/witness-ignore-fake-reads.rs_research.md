# Research: sources/rust/tests/ui/coroutine/witness-ignore-fake-reads.rs

## Purpose
This UI test provides coroutine/generator UI coverage for witness ignore fake reads. It is structured as UI compile behavior with implicit expectation file, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn deref`, `fn next`, `fn is_send`, `fn main`, `struct SendNotSync`, `struct Inner`, `struct SendSync`, `type Target`, `impl std::ops::Deref for SendSync`.
- Notable attributes/features: none declared in this source.
- Test expectation surface: `UI compile behavior with implicit expectation file` with 0 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: `main` entry point, async/await path, match/branching behavior, unsafe operation path, const/static evaluation path.
- `main` is the local entry point used by run-pass tests or as a compact context for compile-time diagnostics.

## Dependencies
- No explicit external crate, auxiliary build, or non-default harness dependency was detected in the listed source.

## Integration points
- Runs as an individual Rust UI test source under the compiler test suite.
- Exercises coroutine syntax, generator lowering, trait obligations, layout, borrow checking, and drop elaboration.

## Risks
- Unsafe, lang-item, or raw memory constructs make this sensitive to validity, layout, and CTFE rule changes.

## Test/build signals
- Expected mode: UI compile behavior with implicit expectation file.
- No inline `//~` diagnostic markers were detected in the source body.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
