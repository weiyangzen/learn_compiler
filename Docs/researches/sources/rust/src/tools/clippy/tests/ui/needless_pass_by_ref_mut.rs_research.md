# Research: sources/rust/src/tools/clippy/tests/ui/needless_pass_by_ref_mut.rs

## Purpose

This is a Clippy UI test for `needless_pass_by_ref_mut` (parameters accepted as `&mut` even though the body only needs shared access). It creates focused Rust snippets whose diagnostics are checked by compiletest; the source contains 34 expected diagnostic annotations marking where the lint should or should not fire.

## Important APIs/Data Structures

Primary lint target(s): `needless_pass_by_ref_mut`. Functions and methods exercised: `foo`, `foo2`, `foo3`, `foo4`, `foo5`, `foo6`, `non_mut_ref`, `bar`, `mushroom`, `method`, `alias_check`, `alias_check2`, `new`, `unused`, `f1`, `f2`, plus 54 more. Local data types and modules: structs `Bar`, `Mut`, `A`, `Data`, `MutSelf`; enums none; traits `Babar`, `method`, `MutSelfTrait`; modules `foo`. Notable method or associated-call surface: `push`, `len`, `pop`, `as_ptr`, `append`, `is_some`. Macros appearing in the fixture include `println`, `vec`.

## Control Flow

`main` drives the scenarios. The fixture combines positive cases marked with `//~` annotations and nearby negative cases that should compile without lint output. Control constructs present in the file include `if`, `else`, `for`, `return`, `?`, and the test relies on compiletest comparing 34 annotated diagnostic sites with Clippy output.

## Dependencies

Imports and extern crates: `use std::ptr::NonNull`. Compiletest directives: `//@no-rustfix`. Crate-level attributes configure `allow( clippy::if_same_then_else, clippy::no_effect, clippy::ptr_arg, clippy::redundant_closure_call, clippy::uninlined_`, `warn(clippy::needless_pass_by_ref_mut)`. The fixture also touches proc-macro crate behavior through `proc_macro` APIs or crate-type directives.

## Integration Points

The file integrates with Clippy's UI-test harness as a source fixture under `tests/ui`; diagnostics for `needless_pass_by_ref_mut` are validated against generated stderr and, where applicable, rustfix output. It uses the default UI-test edition unless overridden by directives. Auxiliary build integration is not required; rustfix policy is `//@no-rustfix`.

## Risks

For `needless_pass_by_ref_mut`, the fixture intentionally includes cases where automated suggestions should be withheld or marked non-machine-applicable; macro expansion and source-span ownership can change whether Clippy should lint or suggest edits; unsafe or ABI-sensitive snippets make semantic preservation more important than style simplification; async lowering can obscure the source shape that the lint is trying to report; configuration attributes can create edition- or target-dependent source shapes. The report should be read as test-surface documentation, not as a full implementation description of the lint pass.

## Test/Build Signals

Useful signals are successful compilation under Clippy's UI harness, stable diagnostic locations for 34 `//~` annotations, and unchanged stderr/fixed-output expectations. The file has a `main` entry point; directive coverage is `//@no-rustfix`. Annotation-like diagnostic comments counted: 34.
