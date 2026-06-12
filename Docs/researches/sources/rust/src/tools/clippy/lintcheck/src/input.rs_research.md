# Research: sources/rust/src/tools/clippy/lintcheck/src/input.rs

## Purpose
This file provides lintcheck source manifest parsing and crate input normalization. It is part of the listed Clippy subset and defines behavior that other files in this work item exercise through cargo, compiletest, or lintcheck flows. The file has 348 line(s), so changes should be reviewed in proportion to whether it is executable code, declarative configuration, or a compact fixture.

## Important APIs/Data Structures
Detected Rust declarations include `fn file_link`, `fn read_crates`, `fn download_and_prepare`, `fn download_and_extract`, `fn get`, `fn is_cache_dir`, `fn create_dirs`, `struct SourceList`, `struct RecursiveOptions`, `struct TomlCrate`, `struct CrateWithSource`, `enum CrateSource`. Notable attributes/features include `#[expect(clippy::too_many_lines)]`, `#[expect(clippy::result_large_err)]`.

## Control Flow
external commands are spawned, so environment variables, paths, and exit statuses govern success.

## Dependencies
The file imports `use std::collections::{HashMap, HashSet}`, `use std::fs::{self}`, `use std::io::{self, ErrorKind}`, `use std::path::{Path, PathBuf}`, `use std::process::Command`, `use std::time::Duration`, `use serde::Deserialize`, `use walkdir::{DirEntry, WalkDir}`, among others.

## Integration Points
Integrated by the lintcheck binary, its CI configuration, and the crate-source manifests used to run Clippy across external crates.

## Risks
panic-prone `unwrap`/`expect` calls are acceptable in many tests/tools but can obscure setup failures; command execution depends on local toolchain paths and environment variables.

## Test/Build Signals
Signals come from building/running the lintcheck crate, invoking its subcommands, and comparing generated lintcheck logs in text, markdown, or JSON formats.
