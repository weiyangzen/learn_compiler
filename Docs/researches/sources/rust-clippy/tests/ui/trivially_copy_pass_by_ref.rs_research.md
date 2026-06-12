# Research: sources/rust-clippy/tests/ui/trivially_copy_pass_by_ref.rs

## Purpose
This Rust Clippy UI test exercises small Copy types passed by reference instead of by value. It enables or otherwise targets `clippy::trivially_copy_pass_by_ref`, `clippy::disallowed_names`, `clippy::extra_unused_lifetimes`, `clippy::needless_lifetimes`, `clippy::needless_pass_by_ref_mut`, `clippy::redundant_field_names`, `clippy::uninlined_format_args` and uses `sources/rust-clippy/tests/ui/trivially_copy_pass_by_ref.rs` as a regression fixture for Clippy diagnostics, suggestions, and false-positive boundaries. At 180 line(s), this is a broad regression fixture.

## Important APIs/Data Structures
- Relevant library/type surface visible in the fixture: `Option`, `ptr::`.
- Local declarations that shape the fixture: `struct Foo(u32);`; `struct Bar([u8; 24]);`; `pub struct Color {`; `struct FooRef<'a> {`; `type Baz = u32;`; `fn good(a: &mut u32, b: u32, c: &Bar) {}`; `fn good_return_implicit_lt_ref(foo: &Foo) -> &u32 {`; `fn good_return_explicit_lt_ref<'a>(foo: &'a Foo) -> &'a u32 {`.
- Lint configuration references: `clippy::trivially_copy_pass_by_ref`, `clippy::disallowed_names`, `clippy::extra_unused_lifetimes`, `clippy::needless_lifetimes`, `clippy::needless_pass_by_ref_mut`, `clippy::redundant_field_names`, `clippy::uninlined_format_args`.

## Control Flow
- Execution or checking enters through `good`; the UI harness compiles the whole file and validates diagnostics rather than relying on runtime assertions.
- The covered control/expression patterns include `for` loops (2).
- Annotated lines use `//~` expectations near the triggering expressions; there are 18 such marker(s).

## Dependencies
- The main dependency is the Clippy UI test harness, which interprets `//@` directives and `//~` annotations during compiletest runs.

## Integration Points
- The report target corresponds to the UI fixture path `sources/rust-clippy/tests/ui/trivially_copy_pass_by_ref.rs`; expected stderr/rustfix artifacts are normally resolved by Clippy compiletest using the same basename.
- It integrates with the lint implementation(s) for `clippy::trivially_copy_pass_by_ref`, `clippy::disallowed_names`, `clippy::extra_unused_lifetimes`, `clippy::needless_lifetimes`, `clippy::needless_pass_by_ref_mut`, `clippy::redundant_field_names`, `clippy::uninlined_format_args`, including suggestion applicability where relevant.
- Harness directives include //@normalize-stderr-test: "\(\d+ byte\)" -> "(N byte)", //@normalize-stderr-test: "\(limit: \d+ byte\)" -> "(limit: N byte)".
- Integration success means the emitted diagnostics continue to match the inline annotations and generated stderr baselines.

## Risks
- The main risk is weakening the fixture by removing the exact syntactic pattern the lint is meant to recognize.

## Test/Build Signals
- The file is expected to produce the annotated Clippy diagnostics under the UI test harness.
- The source contains 18 inline diagnostic expectation marker(s), which are the main oracle for stderr matching.
- Rustfix applicability is expected where the lint normally emits machine-applicable suggestions, unless individual spans are intentionally left unfixable.
- Harness configuration signals: //@normalize-stderr-test: "\(\d+ byte\)" -> "(N byte)"; //@normalize-stderr-test: "\(limit: \d+ byte\)" -> "(limit: N byte)".
- Key top-of-file directives include `//@normalize-stderr-test: "\(\d+ byte\)" -> "(N byte)"`; `//@normalize-stderr-test: "\(limit: \d+ byte\)" -> "(limit: N byte)"`; `#![deny(clippy::trivially_copy_pass_by_ref)]`; `#![allow(`.

