# Research: sources/rustc_codegen_gcc/build_system/src/clean.rs

## Purpose

`sources/rustc_codegen_gcc/build_system/src/clean.rs` is a Rust compiler UI-test source focused on rustc_codegen_gcc build, CI, configuration, and helper tooling. The source anchors one regression or behavior check under `sources/rustc_codegen_gcc/build_system/src` and should be read as part of compiletest's source-plus-directive contract.

## Important APIs and Data Structures

- uses/imports: `use std::fs::remove_dir_all;`, `use std::path::Path;`, `use crate::utils::`
- enums: `enum CleanArg`
- impl blocks: `impl CleanArg`
- functions: `fn new`, `fn usage`, `fn clean_all`, `fn clean_ui_tests`, `pub fn run`

## Control Flow

- Trait or inherent `impl` blocks define the obligations the compiler must accept, reject, or resolve during method selection.
- Local type declarations provide the concrete shapes whose variance, well-formedness, layout, or namespace behavior is checked.

## Dependencies

- `use std::fs::remove_dir_all;`
- `use std::path::Path;`
- `use crate::utils::{get_sysroot_dir, remove_file, run_command};`

## Integration Points

- Lives in the Rust UI test tree at `sources/rustc_codegen_gcc/build_system/src`, so it integrates with compiletest path-based discovery and category-specific expected output handling.
- The filename and directory place the case in the `rustc_codegen_gcc build, CI, configuration, and helper tooling` coverage area.
- Nearby auxiliary or primary tests may share the same compiler feature area, but this report only relies on the listed source file itself.

## Risks

- Because this is a UI test, small edits to spans, item names, feature attributes, or directive flags can change expected diagnostics even when semantic intent is unchanged.

## Test and Build Signals

- Primary signal is the Rust compiletest UI harness for this exact path.
- Absence of inline error annotations suggests pass/build behavior or external stderr expectations drive validation.
