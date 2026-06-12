# Research: sources/rust/tests/ui/unsafe/issue-85435-unsafe-op-in-let-under-unsafe-under-closure.rs

## Purpose

`sources/rust/tests/ui/unsafe/issue-85435-unsafe-op-in-let-under-unsafe-under-closure.rs` is a rustc UI test focused on unsafe operation checking, unsafe block diagnostics, and lints. It provides positive compile-pass coverage for a named regression for the source pattern named by `issue-85435-unsafe-op-in-let-under-unsafe-under-closure.rs`. The file-level comments state the scenario as: This is issue #85435. But the real story is reflected in issue #85561, where a bug in the implementation of feature(capture_disjoint_fields) () was exposed to non-feature-gated code by a diagnostic changing PR that removed the gating in one case.

## Important APIs/Data Structures

Important declared items are `fn main`. Imports and external crate hooks are only the Rust prelude and local declarations are used. The source also exercises `unsafe operations`.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `fn main`. 1 explicit unsafe block(s) mark operations whose checking is part of the scenario. The expected end state is successful compilation without necessarily running the binary.

## Dependencies

The file is otherwise self-contained and relies on rustc UI harness semantics plus the Rust prelude.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unsafe/issue-85435-unsafe-op-in-let-under-unsafe-under-closure.rs`. Compiletest reads the directives (`check-pass`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for unsafe operation checking, unsafe block diagnostics, and lints.

## Risks

Unsafe operations and union field access must remain test-only patterns; changing them casually can introduce UB in run-pass tests or weaken the intended compiler diagnostic.

## Test/Build Signals

Compiletest directives: `check-pass`. Inline diagnostic markers: none. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unsafe/issue-85435-unsafe-op-in-let-under-unsafe-under-closure.rs` or compile the file with the directive-equivalent flags; success or stderr-baseline comparison is the main signal. The report was generated from this source file only and does not imply that the test was executed here.
