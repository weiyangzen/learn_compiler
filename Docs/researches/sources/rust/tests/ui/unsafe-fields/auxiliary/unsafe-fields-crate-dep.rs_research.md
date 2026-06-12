# Research: sources/rust/tests/ui/unsafe-fields/auxiliary/unsafe-fields-crate-dep.rs

## Purpose

`sources/rust/tests/ui/unsafe-fields/auxiliary/unsafe-fields-crate-dep.rs` is a rustc UI test focused on unsafe fields syntax, privacy, auto traits, and codegen checks. It provides auxiliary crate or fixture coverage for the source pattern named by `unsafe-fields-crate-dep.rs`.

## Important APIs/Data Structures

Important declared items are `struct WithUnsafeField`. Imports and external crate hooks are only the Rust prelude and local declarations are used. The source also exercises `unsafe operations`.

## Control Flow

Compiletest drives the file as a crate-level compilation case; most behavior is exercised during parsing, resolution, type checking, borrow checking, or lowering. The visible item graph includes `struct WithUnsafeField`. The expected end state is governed by compiletest directives and stderr comparison for this UI test.

## Dependencies

Nightly feature gates appear in crate attributes: `unsafe_fields`. The file is otherwise self-contained and relies on rustc UI harness semantics plus the Rust prelude.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unsafe-fields/auxiliary/unsafe-fields-crate-dep.rs`. Compiletest reads the directives (no explicit compiletest directives), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for unsafe fields syntax, privacy, auto traits, and codegen checks.

## Risks

Unsafe operations and union field access must remain test-only patterns; changing them casually can introduce UB in run-pass tests or weaken the intended compiler diagnostic.

## Test/Build Signals

Compiletest directives: no explicit directives. Inline diagnostic markers: none. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unsafe-fields/auxiliary/unsafe-fields-crate-dep.rs` or compile the file with the directive-equivalent flags; success or stderr-baseline comparison is the main signal. The report was generated from this source file only and does not imply that the test was executed here.
