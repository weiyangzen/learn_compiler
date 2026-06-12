# Research: sources/rust/tests/ui/uninhabited/auxiliary/staged-api.rs

## Purpose

`sources/rust/tests/ui/uninhabited/auxiliary/staged-api.rs` is a rustc UI test focused on uninhabited type analysis, reachability, and pattern usefulness. It provides auxiliary crate or fixture coverage for the source pattern named by `staged-api.rs`.

## Important APIs/Data Structures

Important declared items are `struct Foo`, `enum MyCoroutineState`. Imports and external crate hooks are only the Rust prelude and local declarations are used. The source also exercises no special surface syntax beyond the listed items.

## Control Flow

Compiletest drives the file as a crate-level compilation case; most behavior is exercised during parsing, resolution, type checking, borrow checking, or lowering. The visible item graph includes `struct Foo`, `enum MyCoroutineState`. The expected end state is governed by compiletest directives and stderr comparison for this UI test.

## Dependencies

Nightly feature gates appear in crate attributes: `staged_api`. The file is otherwise self-contained and relies on rustc UI harness semantics plus the Rust prelude.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/uninhabited/auxiliary/staged-api.rs`. Compiletest reads the directives (no explicit compiletest directives), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for uninhabited type analysis, reachability, and pattern usefulness.

## Risks

The main risk is losing the narrow regression shape: small syntax or type changes can turn the test into coverage for a different compiler path.

## Test/Build Signals

Compiletest directives: no explicit directives. Inline diagnostic markers: none. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/uninhabited/auxiliary/staged-api.rs` or compile the file with the directive-equivalent flags; success or stderr-baseline comparison is the main signal. The report was generated from this source file only and does not imply that the test was executed here.
