# Research: sources/rust/src/tools/clippy/tests/ui/ptr_arg.rs
## Purpose
- This source is a focused Clippy UI coverage for `ptr_arg`. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 14 expects `ptr_arg` near `fn do_vec(x: &Vec<i64>) {`; line 20 expects `ptr_arg` near `fn do_vec_mut(x: &mut Vec<i64>) {`; line 26 expects `ptr_arg` near `fn do_vec_mut2(x: &mut Vec<i64>) {`; line 33 expects `ptr_arg` near `fn do_str(x: &String) {`.

## Important APIs/Data Structures
- Primary lint surface: `ptr_arg`.
- Suppressed helper lints: `many_single_char_names`, `needless_lifetimes`, `redundant_clone`, `needless_pass_by_ref_mut`, `ptr_arg`.
- Imports and external crates: `use std::borrow::Cow`, `use std::path::{Path, PathBuf}`, `use std::path::PathBuf`, `use std::ops::Deref`.
- Defined functions, types, constants, or macros include `do_vec`, `do_vec_mut`, `do_vec_mut2`, `do_str`, `do_str_mut`, `do_path`, `do_path_mut`, `main`, `do_item`, `cloned`, `str_cloned`, `path_cloned`.
- Important APIs and operations exercised include `do_vec`, `do_vec_mut`, `do_vec_mut2`, `x.len`, `x.is_empty`, `do_str`, `do_str_mut`, `do_path`, `do_path_mut`, `main`, `do_item`, `impl`, `cloned`, `x.clone`.

## Control Flow
- Builds raw-pointer, reference, cast, offset, and comparison expressions in small functions so lint expectations attach to the exact pointer operation.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.
- The UI harness is told not to apply rustfix because suggestions are intentionally overlapping, ambiguous, or otherwise unfixable.

## Dependencies
- Compiletest directives: `//@no-rustfix`.
- Rust dependencies are visible through imports: `use std::borrow::Cow`, `use std::path::{Path, PathBuf}`, `use std::path::PathBuf`, `use std::ops::Deref`.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- External surface in this file is limited to `use std::borrow::Cow`, `use std::path::{Path, PathBuf}`, `use std::path::PathBuf`, `use std::ops::Deref`.

## Risks
- Rustfix output is deliberately disabled, so changing suggestion applicability may require updating test directives and stderr expectations.
- Expected behavior is tied to ``ptr_arg``; lint renames or diagnostic wording changes require synchronized UI-output updates.

## Test/Build Signals
- Contains 33 `//~` expectation marker(s) for `ptr_arg`, `ERROR`.
- UI directives present: `//@no-rustfix`.
- Lint levels are declared in-file, so compiletest can run the fixture without relying on global lint configuration.
- Rustfix is explicitly disabled for this fixture.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

