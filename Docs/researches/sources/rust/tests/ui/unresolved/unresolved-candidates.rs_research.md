# Research: sources/rust/tests/ui/unresolved/unresolved-candidates.rs

## Purpose

`sources/rust/tests/ui/unresolved/unresolved-candidates.rs` is a rustc UI test focused on name resolution failure diagnostics and import recovery. It provides negative diagnostic coverage for the source pattern named by `unresolved-candidates.rs`.

## Important APIs/Data Structures

Important declared items are `mod a`, `trait Trait`, `mod b`, `mod c`, `impl Trait for () {} //~ ERROR cannot find trait `Trait` in this scope`, `fn main`. Imports and external crate hooks are `Trait`. The source also exercises ``impl Trait``.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `mod a`, `trait Trait`, `mod b`, `mod c`, `impl Trait for () {} //~ ERROR cannot find trait `Trait` in this scope`, `fn main`. Inline `//~` annotations expect 2 diagnostic marker(s), binding the control-flow end state to specific compiler errors, warnings, notes, or help text.

## Dependencies

Edition directives: `edition:2015`. Source-level dependencies include `Trait`.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unresolved/unresolved-candidates.rs`. Compiletest reads the directives (`edition:2015`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for name resolution failure diagnostics and import recovery.

## Risks

Diagnostic wording, primary span selection, or suggestion applicability can drift and make the stderr expectations fail even when the semantic behavior is intentional.

## Test/Build Signals

Compiletest directives: `edition:2015`. Inline diagnostic markers: error=2. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unresolved/unresolved-candidates.rs` or compile the file with the directive-equivalent flags; `//~` annotations are the main expected-output signal. The report was generated from this source file only and does not imply that the test was executed here.
