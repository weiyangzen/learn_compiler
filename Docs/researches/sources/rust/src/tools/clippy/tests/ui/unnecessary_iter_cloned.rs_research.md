# Research: sources/rust/src/tools/clippy/tests/ui/unnecessary_iter_cloned.rs

## Purpose
Clippy UI regression fixture for `uninlined_format_args` with supporting coverage for `unnecessary_to_owned`, `unused_assignments`. The file is 206 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `uninlined_format_args`, `unnecessary_to_owned`, `unused_assignments`.
- Crate attributes/directives include: `allow(unused_assignments, clippy::uninlined_format_args)`, `warn(clippy::unnecessary_to_owned)`.
- Functions: `main`, `check_files`, `check_files_vec`, `check_files_ref`, `check_files_mut`, `check_files_ref_mut`, `check_files_self_and_arg`, `check_files_mut_path_buf`, `get_file_path`, `check_mut_iteratee_and_modify_inner_variable`, `list`, `foo`, and 2 more.
- Types and traits: `Test`, `FileType`.
- Modules/macros: `issue_12821`.
- Method-call surface under test includes: `iter`, `copied`, `is_file`, `join`, `cloned`, `list`, `to_vec`, `chars`, `collect`, `enumerate`.
- Macro-call surface includes: `vec`, `println`.

## Control flow
`main` acts as the compile-time driver that instantiates lint-positive and lint-negative examples; helper functions such as `check_files`, `check_files_vec`, `check_files_ref`, `check_files_mut`, `check_files_ref_mut`, and 8 more isolate individual cases; modules `issue_12821` group issue regressions or special environments.

## Dependencies
The fixture uses only prelude/core language constructs unless individual examples introduce fully qualified paths inline.

## Integration points
- Integrated through Clippy's UI compiletest suite under `src/tools/clippy/tests/ui`.
- The `#![warn]`, `#![deny]`, `#![allow]`, and `//~` annotations define the expected lint surface and diagnostic locations.

## Risks
- The main risk is overfitting the lint to these examples while missing nearby syntactic variants.

## Test/build signals
- Expected diagnostics are encoded with 5 `//~` annotations.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
