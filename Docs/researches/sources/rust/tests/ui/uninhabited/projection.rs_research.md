# Research: sources/rust/tests/ui/uninhabited/projection.rs

## Purpose

`sources/rust/tests/ui/uninhabited/projection.rs` is a rustc UI test focused on uninhabited type analysis, reachability, and pattern usefulness. It provides positive compile-pass coverage for the source pattern named by `projection.rs`.

## Important APIs/Data Structures

Important declared items are `trait Tag`, `type TagType`, `enum Keep`, `enum Erase`, `impl Tag for Keep`, `type TagType`, `impl Tag for Erase`, `type TagType`, `enum TagInt`, `fn test`, plus 1 more. Imports and external crate hooks are only the Rust prelude and local declarations are used. The source also exercises no special surface syntax beyond the listed items.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `trait Tag`, `type TagType`, `enum Keep`, `enum Erase`, `impl Tag for Keep`, `type TagType`, plus 5 more. The expected end state is successful compilation without necessarily running the binary.

## Dependencies

Nightly feature gates appear in crate attributes: `never_type, exhaustive_patterns`. The file is otherwise self-contained and relies on rustc UI harness semantics plus the Rust prelude.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/uninhabited/projection.rs`. Compiletest reads the directives (`check-pass`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for uninhabited type analysis, reachability, and pattern usefulness.

## Risks

The main risk is losing the narrow regression shape: small syntax or type changes can turn the test into coverage for a different compiler path.

## Test/Build Signals

Compiletest directives: `check-pass`. Inline diagnostic markers: none. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/uninhabited/projection.rs` or compile the file with the directive-equivalent flags; success or stderr-baseline comparison is the main signal. The report was generated from this source file only and does not imply that the test was executed here.
