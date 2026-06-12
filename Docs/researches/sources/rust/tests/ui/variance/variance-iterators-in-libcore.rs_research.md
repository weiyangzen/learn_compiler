# Research: sources/rust/tests/ui/variance/variance-iterators-in-libcore.rs

## Purpose

`sources/rust/tests/ui/variance/variance-iterators-in-libcore.rs` is a Rust compiler UI-test source focused on variance inference, region variance, trait matching, and type parameter subtyping. The source anchors one regression or behavior check under `sources/rust/tests/ui/variance` and should be read as part of compiletest's source-plus-directive contract.

## Important APIs and Data Structures

- crate attributes: `#![allow(dead_code)]`
- uses/imports: `use std::iter::`
- functions: `fn fuse_covariant`, `fn zip_covariant`, `fn main`

## Control Flow

- Execution or checking centers on `main`, where the test constructs the relevant expressions, calls, imports, or type relationships.
- Test directives steer the compiletest harness: `@ run-pass`.

## Dependencies

- `use std::iter::{Fuse, Zip};`

## Integration Points

- Lives in the Rust UI test tree at `sources/rust/tests/ui/variance`, so it integrates with compiletest path-based discovery and category-specific expected output handling.
- The filename and directory place the case in the `variance inference, region variance, trait matching, and type parameter subtyping` coverage area.
- Nearby auxiliary or primary tests may share the same compiler feature area, but this report only relies on the listed source file itself.

## Risks

- The test is expected to compile and execute successfully.
- Because this is a UI test, small edits to spans, item names, feature attributes, or directive flags can change expected diagnostics even when semantic intent is unchanged.

## Test and Build Signals

- Primary signal is the Rust compiletest UI harness for this exact path.
- Source directives observed: `@ run-pass`.
- Absence of inline error annotations suggests pass/build behavior or external stderr expectations drive validation.
