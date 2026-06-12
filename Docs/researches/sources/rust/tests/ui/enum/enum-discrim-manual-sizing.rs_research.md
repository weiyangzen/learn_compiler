# Research: sources/rust/tests/ui/enum/enum-discrim-manual-sizing.rs

## Purpose
`sources/rust/tests/ui/enum/enum-discrim-manual-sizing.rs` is a rustc UI-test source focused on enum syntax, variant construction, matching, casts, namespace behavior, and representation diagnostics. The file is driven by compiletest directives and embedded source expectations; it has 111 lines and 1978 bytes. Harness outcome directives visible in the source: `run-pass`.

## Important APIs/Data Structures
- Test directives: `run-pass`.
- Crate attributes: `#![allow(dead_code)]`.
- Item attributes include `#[repr(i8)]`, `#[repr(u8)]`, `#[repr(i16)]`, `#[repr(u16)]`, `#[repr(i32)]`, `#[repr(u32)]`, `#[repr(i64)]`, `#[repr(u64)]`, `... 5 additional entries omitted from this compact per-file summary.`.
- Declared Rust items: `enum Ei8`, `enum Eu8`, `enum Ei16`, `enum Eu16`, `enum Ei32`, `enum Eu32`, `enum Ei64`, `enum Eu64`, `enum Eint`, `enum Euint`, `enum Eu8NonCLike`, `enum Ei64NonCLike`, `enum Eu64NonCLike`, `fn main`, ... 1 additional entries omitted from this compact per-file summary..
- Item-kind counts: `enum`=13, `fn`=2.
- `Ei8` variants include `Ai8`, `Bi8`.
- `Eu8` variants include `Au8`, `Bu8`.
- `Ei16` variants include `Ai16`, `Bi16`.
- `Eu16` variants include `Au16`, `Bu16`.
- `Ei32` variants include `Ai32`, `Bi32`.
- `Eu32` variants include `Au32`, `Bu32`.
- ... 7 additional entries omitted from this compact per-file summary.
- Macro calls visible in the test include `assert_eq!`.

## Control Flow
- There is no ordinary `main` entry point; control flow is exercised during parsing, name resolution, type checking, const evaluation, or auxiliary-crate compilation.
- Assertions are part of the observable behavior and turn layout, cast, macro, or expression results into run-pass checks.
- No inline `//~` diagnostics are present, so success is checked by compilation or execution rather than matched error text.

## Dependencies
- Imports: `use std::mem::{size_of, align_of}`.

## Integration Points
- Belongs to `tests/ui/enum`, so it integrates with rustc compiletest as a focused regression or behavior check for enum syntax, variant construction, matching, casts, namespace behavior, and representation diagnostics.
- `//@` directives are the primary contract with compiletest, controlling revisions, editions, flags, run mode, auxiliary crates, or environment settings.
- It touches enum item lowering, variant namespace resolution, pattern/constructor checking, cast rules, representation sizing, and exhaustiveness diagnostics.

## Risks
- Representation, discriminant, and variant-layout behavior is easy to regress because it spans type checking, const evaluation, layout calculation, and codegen.

## Test/Build Signals
- Compiletest directives found: `run-pass`.
- Embedded diagnostic annotations: `0`.
- Contains source assertions, giving run-pass tests concrete runtime or const-evaluation checks.
