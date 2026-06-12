# Research: sources/rustc_codegen_gcc/build_system/src/build.rs

## Purpose

`sources/rustc_codegen_gcc/build_system/src/build.rs` is a Rust compiler UI-test source focused on rustc_codegen_gcc build, CI, configuration, and helper tooling. The source anchors one regression or behavior check under `sources/rustc_codegen_gcc/build_system/src` and should be read as part of compiletest's source-plus-directive contract.

## Important APIs and Data Structures

- uses/imports: `use std::collections::HashMap;`, `use std::ffi::OsStr;`, `use std::fs;`, `use std::os::unix::fs::symlink;`, `use std::path::`, `use crate::config::`, `use crate::utils::{ create_dir, get_sysroot_dir, run_command, run_command_with_output_and_env, walk_dir, };`
- structs: `struct BuildArg`
- impl blocks: `impl BuildArg`
- functions: `fn new`, `fn usage`, `fn cleanup_sysroot_previous_build`, `pub fn build_sysroot`, `fn build_codegen`, `pub fn run`

## Control Flow

- Trait or inherent `impl` blocks define the obligations the compiler must accept, reject, or resolve during method selection.
- Local type declarations provide the concrete shapes whose variance, well-formedness, layout, or namespace behavior is checked.

## Dependencies

- `use std::collections::HashMap;`
- `use std::ffi::OsStr;`
- `use std::fs;`
- `use std::os::unix::fs::symlink;`
- `use std::path::{Path, PathBuf};`
- `use crate::config::{Channel, ConfigInfo};`
- `use crate::utils::{ create_dir, get_sysroot_dir, run_command, run_command_with_output_and_env, walk_dir, };`

## Integration Points

- Lives in the Rust UI test tree at `sources/rustc_codegen_gcc/build_system/src`, so it integrates with compiletest path-based discovery and category-specific expected output handling.
- The filename and directory place the case in the `rustc_codegen_gcc build, CI, configuration, and helper tooling` coverage area.
- Nearby auxiliary or primary tests may share the same compiler feature area, but this report only relies on the listed source file itself.

## Risks

- Because this is a UI test, small edits to spans, item names, feature attributes, or directive flags can change expected diagnostics even when semantic intent is unchanged.

## Test and Build Signals

- Primary signal is the Rust compiletest UI harness for this exact path.
- Absence of inline error annotations suggests pass/build behavior or external stderr expectations drive validation.
