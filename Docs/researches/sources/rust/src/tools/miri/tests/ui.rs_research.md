# Research: sources/rust/src/tools/miri/tests/ui.rs

## Purpose
This is the Miri UI-test harness entry point, configuring `ui_test`, native-library setup, target/host selection, and run modes.

## Important APIs/data structures
Important APIs/data structures include `Mode`, `WithDependencies`, `Dependencies`, `miri_config`, `run_tests`, regex filters, `BuildManager`, `Command`, and `OnceLock`. File-local definitions include `Mode`, `miri_path`, `build_native_lib`, `WithDependencies`, `miri_config`, `run_tests`, `regexes`, `S`, `Dependencies`, `ui`, `get_host`, `get_target`, `main`, `run_mode`.

## Control flow
Control flow starts in `main`, derives host/target and mode, builds configuration, prepares dependencies, and dispatches `ui_test` execution through `run_tests`.

## Dependencies
Direct dependencies include `use std::env;`, `use std::num::NonZero;`, `use std::path::{Path, PathBuf};`, `use std::process::Command;`, `use std::sync::OnceLock;`, `use colored::*;`, `use regex::bytes::Regex;`, `use ui_test::build_manager::BuildManager;`.

## Integration points
Integration point is the test runner binary invoked by Miri development workflows and CI to execute compile-fail/run-pass UI suites.

## Risks
Key risks: the main risk is weakening assertions so the file still runs but no longer guards the original regression.

## Test/build signals
Build signal is the Miri pass-test harness: the program should compile and execute to completion with assertions intact.
