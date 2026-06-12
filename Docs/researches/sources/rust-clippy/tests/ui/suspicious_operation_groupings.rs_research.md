# Research: sources/rust-clippy/tests/ui/suspicious_operation_groupings.rs

## Purpose
This Rust Clippy UI test exercises operator grouping that looks precedence-sensitive or mistaken. It enables or otherwise targets `clippy::suspicious_operation_groupings`, `clippy::eq_op`, `clippy::manual_midpoint` and uses `sources/rust-clippy/tests/ui/suspicious_operation_groupings.rs` as a regression fixture for Clippy diagnostics, suggestions, and false-positive boundaries. At 236 line(s), this is a broad regression fixture.

## Important APIs/Data Structures
- Relevant library/type surface visible in the fixture: `Vec`.
- Frequent method-call surface: `.a()` (1).
- Local declarations that shape the fixture: `struct Vec3 {`; `impl Eq for Vec3 {}`; `impl PartialEq for Vec3 {`; `fn eq(&self, other: &Self) -> bool {`; `struct S {`; `fn buggy_ab_cmp(s1: &S, s2: &S) -> bool {`; `struct SaOnly {`; `impl S {`.
- Lint configuration references: `clippy::suspicious_operation_groupings`, `clippy::eq_op`, `clippy::manual_midpoint`.

## Control Flow
- Execution or checking enters through `eq`; the UI harness compiles the whole file and validates diagnostics rather than relying on runtime assertions.
- The covered control/expression patterns include `for` loops (2); swap-like operations (1).
- Annotated lines use `//~` expectations near the triggering expressions; there are 26 such marker(s).
- The `main` function groups positive and negative examples so type checking sees realistic expression contexts.

## Dependencies
- The main dependency is the Clippy UI test harness, which interprets `//@` directives and `//~` annotations during compiletest runs.

## Integration Points
- The report target corresponds to the UI fixture path `sources/rust-clippy/tests/ui/suspicious_operation_groupings.rs`; expected stderr/rustfix artifacts are normally resolved by Clippy compiletest using the same basename.
- It integrates with the lint implementation(s) for `clippy::suspicious_operation_groupings`, `clippy::eq_op`, `clippy::manual_midpoint`, including suggestion applicability where relevant.
- Harness directives include //@compile-flags: -Zdeduplicate-diagnostics=yes.
- Integration success means the emitted diagnostics continue to match the inline annotations and generated stderr baselines.

## Risks
- Many diagnostic markers make span drift likely when adding or reformatting examples.

## Test/Build Signals
- The file is expected to produce the annotated Clippy diagnostics under the UI test harness.
- The source contains 26 inline diagnostic expectation marker(s), which are the main oracle for stderr matching.
- Rustfix applicability is expected where the lint normally emits machine-applicable suggestions, unless individual spans are intentionally left unfixable.
- Harness configuration signals: //@compile-flags: -Zdeduplicate-diagnostics=yes.
- Key top-of-file directives include `//@compile-flags: -Zdeduplicate-diagnostics=yes`; `#![warn(clippy::suspicious_operation_groupings)]`; `#![allow(dead_code, unused_parens, clippy::eq_op, clippy::manual_midpoint)]`.

