# Research: sources/rust/tests/ui/typeck/rhs-ty-hint-134162.rs

## Purpose

`sources/rust/tests/ui/typeck/rhs-ty-hint-134162.rs` is a rustc UI test focused on type checking and diagnostic recovery with suggestion span validation. It provides UI regression coverage for a named regression for the source pattern named by `rhs-ty-hint-134162.rs`. The file-level comments state the scenario as: ! Regression test for <https://github.com/rust-lang/rust/issues/134162>. ! ! <https://github.com/rust-lang/rust/pull/110877> introduced RHS type hints for when a ty doesn't ! support a bin op. In the suggestion path, there was a `delay_bug`. ! <https://github.com/rust-lang/rust/pull/121208> converted this `delay_bug` to `bug`, which did ! not trigger any test failures as we did not have test coverage for this particular case. This ! manifested in an ICE as reported in <https://github.com/rust-lang/rust/issues/134162>.

## Important APIs/Data Structures

Important declared items are `fn main`, `struct X`. Imports and external crate hooks are only the Rust prelude and local declarations are used. The source also exercises no special surface syntax beyond the listed items.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `fn main`, `struct X`. The expected end state is governed by compiletest directives and stderr comparison for this UI test.

## Dependencies

Configuration directives: `revisions: e2018 e2021 e2024`. The file is otherwise self-contained and relies on rustc UI harness semantics plus the Rust prelude.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/typeck/rhs-ty-hint-134162.rs`. Compiletest reads the directives (`revisions: e2018 e2021 e2024`, `[e2018] edition: 2018`, `[e2021] edition: 2021`, `[e2024] edition: 2024`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for type checking and diagnostic recovery with suggestion span validation.

## Risks

The main risk is losing the narrow regression shape: small syntax or type changes can turn the test into coverage for a different compiler path.

## Test/Build Signals

Compiletest directives: `revisions: e2018 e2021 e2024`, `[e2018] edition: 2018`, `[e2021] edition: 2021`, `[e2024] edition: 2024`. Inline diagnostic markers: none. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/typeck/rhs-ty-hint-134162.rs` or compile the file with the directive-equivalent flags; success or stderr-baseline comparison is the main signal. The report was generated from this source file only and does not imply that the test was executed here.
