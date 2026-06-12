# Research: sources/rust/tests/ui/enum-discriminant/invalid-niche-discriminant.rs

## Purpose
`sources/rust/tests/ui/enum-discriminant/invalid-niche-discriminant.rs` is a rustc UI-test source focused on enum discriminant assignment, representation, niche layout, and CTFE discriminant evaluation. The file is driven by compiletest directives and embedded source expectations; it has 25 lines and 626 bytes. The expected behavior is primarily a diagnostic test, using inline `//~` annotations rather than a run-pass assertion.

## Important APIs/Data Structures
- Test directives: `needs-rustc-debug-assertions`, `revisions: normal with_delayed`, `[with_delayed] compile-flags: -Z eagerly-emit-delayed-bugs`.
- Crate attributes: `#![crate_type = "lib"]`.
- Declared Rust items: `enum E`, `static C`.
- Item-kind counts: `enum`=1, `static`=1.
- `E` variants include `S0`, `Bar`.

## Control Flow
- There is no ordinary `main` entry point; control flow is exercised during parsing, name resolution, type checking, const evaluation, or auxiliary-crate compilation.
- Inline diagnostics expected by compiletest: `//~^ ERROR must be specified`; `//~^ ERROR no variant named`.

## Dependencies
- The file relies only on the Rust test harness and standard prelude/core behavior visible in the source; no auxiliary files are consulted for this report.

## Integration Points
- Belongs to `tests/ui/enum-discriminant`, so it integrates with rustc compiletest as a focused regression or behavior check for enum discriminant assignment, representation, niche layout, and CTFE discriminant evaluation.
- `//@` directives are the primary contract with compiletest, controlling revisions, editions, flags, run mode, auxiliary crates, or environment settings.
- Inline `//~` annotations bind compiler diagnostics to exact source spans and message fragments, making this file sensitive to diagnostic wording and recovery changes.
- It touches enum layout/discriminant logic shared by type checking, constant evaluation, pattern matching, niche optimization, and codegen discriminant reads.

## Risks
- Diagnostic wording, labels, or recovery spans are part of the contract; compiler refactors can require deliberate expectation updates.
- Representation, discriminant, and variant-layout behavior is easy to regress because it spans type checking, const evaluation, layout calculation, and codegen.

## Test/Build Signals
- Compiletest directives found: `needs-rustc-debug-assertions`, `revisions: normal with_delayed`, `[with_delayed] compile-flags: -Z eagerly-emit-delayed-bugs`.
- Embedded diagnostic annotations: `2`.
