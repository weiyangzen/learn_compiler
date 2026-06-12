# Research: sources/rust/src/tools/clippy/tests/ui/implicit_clone.rs

## Purpose
This Clippy UI test fixture exercises implicit cloning through conversion APIs. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior. Source comments/directives highlight cases such as: badly named method; we expect no lint for this; we expect no lints for this.

## Important APIs/Data Structures
- Clippy lint gates: `clippy::implicit_clone`, `clippy::clone_on_copy`, `clippy::redundant_clone`, `clippy::ptr_arg`.
- Imports/modules used by the fixture: `use std::borrow::Borrow;`, `use std::ffi::{OsStr, OsString};`, `use std::path::PathBuf;`, `mod weird { #[allow(clippy::ptr_arg)] pub fn to_vec(v: &Vec<u32>) -> Vec<u32> { v.clone() } } fn main() { let vec = vec![5];`.
- Local data types include `Kitten`, `BorrowedKitten`, `NoClone`.
- Implementation blocks cover `Kitten`, `Borrow<BorrowedKitten> for Kitten`, `ToOwned for BorrowedKitten`, `ToOwned for NoClone`.
- Callable entry points and helpers include `return_owned_from_slice`, `own_same`, `own_same_from_ref`, `own_different`, `to_vec`, `borrow`, `to_owned`, `main`.
- Notable macro calls include `vec`, which are part of the syntactic surface the UI test feeds to Clippy.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.
- Loop bodies provide repeated access patterns that distinguish acceptable iteration from linted forms.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.
- Direct dependency surface from imports/modules: `std::borrow::Borrow`, `std::ffi::{OsStr, OsString}`, `std::path::PathBuf`, `mod weird { #[allow(clippy::ptr_arg)] pub fn to_vec(v: &Vec<u32>) -> Vec<u32> { v.clone() } } fn main() { let vec = vec![5]`.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (13 marker-bearing lines), making span stability part of the contract.
- Auxiliary crates or modules connect this file to sibling test inputs.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.
- Macro expansion and hygiene can hide the original span, so diagnostics must avoid suggesting edits in generated or ambiguous code.

## Test/Build Signals
- Source size: 144 lines, 124 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::implicit_clone`, `clippy::clone_on_copy`, `clippy::redundant_clone`, `clippy::ptr_arg`.
- Inline annotations provide 13 local diagnostic expectations for stderr comparison.
