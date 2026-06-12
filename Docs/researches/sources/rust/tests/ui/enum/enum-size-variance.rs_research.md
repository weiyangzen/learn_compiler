# Research: sources/rust/tests/ui/enum/enum-size-variance.rs

## Purpose
`sources/rust/tests/ui/enum/enum-size-variance.rs` is a rustc UI-test source focused on enum syntax, variant construction, matching, casts, namespace behavior, and representation diagnostics. The file is driven by compiletest directives and embedded source expectations; it has 35 lines and 631 bytes. Harness outcome directives visible in the source: `run-pass`.

## Important APIs/Data Structures
- Test directives: `run-pass`.
- Crate attributes: `#![warn(variant_size_differences)]`, `#![allow(dead_code)]`.
- Item attributes include `#[allow(variant_size_differences)]`.
- Declared Rust items: `enum Enum1`, `enum Enum2`, `enum Enum3`, `enum Enum4`, `enum Enum5`, `enum Enum6`, `enum Enum7`, `fn main`.
- Item-kind counts: `enum`=7, `fn`=1.
- `Enum1` variants include `B`, `C`, `E`, `F`, `I`, `J`, `i64`, `i64`, ... (11 total).
- `Enum6` variants include `O`, `P`, `Q`.
- `Enum7` variants include `R`, `i64`, `i64`, `i64`, `S`, `T`.

## Control Flow
- There is no ordinary `main` entry point; control flow is exercised during parsing, name resolution, type checking, const evaluation, or auxiliary-crate compilation.
- Inline diagnostics expected by compiletest: `L(i64, i64, i64, i64), //~ WARNING three times larger`.

## Dependencies
- The file relies only on the Rust test harness and standard prelude/core behavior visible in the source; no auxiliary files are consulted for this report.

## Integration Points
- Belongs to `tests/ui/enum`, so it integrates with rustc compiletest as a focused regression or behavior check for enum syntax, variant construction, matching, casts, namespace behavior, and representation diagnostics.
- `//@` directives are the primary contract with compiletest, controlling revisions, editions, flags, run mode, auxiliary crates, or environment settings.
- Inline `//~` annotations bind compiler diagnostics to exact source spans and message fragments, making this file sensitive to diagnostic wording and recovery changes.
- It touches enum item lowering, variant namespace resolution, pattern/constructor checking, cast rules, representation sizing, and exhaustiveness diagnostics.

## Risks
- Diagnostic wording, labels, or recovery spans are part of the contract; compiler refactors can require deliberate expectation updates.
- Representation, discriminant, and variant-layout behavior is easy to regress because it spans type checking, const evaluation, layout calculation, and codegen.

## Test/Build Signals
- Compiletest directives found: `run-pass`.
- Embedded diagnostic annotations: `1`.
