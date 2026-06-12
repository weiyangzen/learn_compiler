# Research: sources/rust/src/tools/clippy/tests/ui/redundant_clone.rs
## Purpose
- This source is a focused Clippy UI coverage for `redundant_clone`. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 16 expects `redundant_clone` near `let _s = ["lorem", "ipsum"].join(" ").to_string();`; line 20 expects `redundant_clone` near `let _s = s.clone();`; line 24 expects `redundant_clone` near `let _s = s.to_string();`; line 28 expects `redundant_clone` near `let _s = s.to_owned();`.

## Important APIs/Data Structures
- Primary lint surface: `redundant_clone`.
- Suppressed helper lints: `drop_non_drop`, `implicit_clone`, `pathbuf_init_then_push`, `uninlined_format_args`, `unnecessary_literal_unwrap`, `redundant_clone`, `clone_on_copy`.
- Imports and external crates: `use std::ffi::OsString`, `use std::path::Path`, `use std::convert::identity as id`, `use std::mem::ManuallyDrop`, `use std::sync::Arc`, `use std::collections::HashMap`, `use std::path::PathBuf`, `use std::fmt::Display`.
- Defined functions, types, constants, or macros include `main`, `with_branch`, `cannot_double_move`, `drop`, `cannot_move_from_type_with_drop`, `borrower_propagation`, `b`, `not_consumed`, `issue_5405`, `manually_drop`, `clone_then_move_cloned`, `foo`.
- Important APIs and operations exercised include `main`, `join`, `to_string`, `String::from`, `s.clone`, `s.to_string`, `s.to_owned`, `Path::new`, `to_owned`, `to_path_buf`, `OsString::new`, `to_os_string`, `String::new`, `clone`.

## Control Flow
- Top-level flow is organized around ``with_branch`, `cannot_double_move`, `drop`, `cannot_move_from_type_with_drop`, `borrower_propagation`, `b`` plus `main` or compile-only entry points.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.

## Dependencies
- Rust dependencies are visible through imports: `use std::ffi::OsString`, `use std::path::Path`, `use std::convert::identity as id`, `use std::mem::ManuallyDrop`, `use std::sync::Arc`, `use std::collections::HashMap`, `use std::path::PathBuf`, `use std::fmt::Display`.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- External surface in this file is limited to `use std::ffi::OsString`, `use std::path::Path`, `use std::convert::identity as id`, `use std::mem::ManuallyDrop`, `use std::sync::Arc`.

## Risks
- Unsafe or low-level operations are present only to expose lint behavior; semantic cleanup can invalidate the test intent.
- Expected behavior is tied to ``redundant_clone``; lint renames or diagnostic wording changes require synchronized UI-output updates.

## Test/Build Signals
- Contains 15 `//~` expectation marker(s) for `redundant_clone`.
- Lint levels are declared in-file, so compiletest can run the fixture without relying on global lint configuration.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

