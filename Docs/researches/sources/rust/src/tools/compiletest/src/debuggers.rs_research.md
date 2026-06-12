# Research: sources/rust/src/tools/compiletest/src/debuggers.rs

## Purpose
Finds and records debugger executables/versions for compiletest debuginfo tests, covering CDB, GDB, and LLDB discovery paths. The source currently has 181 lines and 6320 bytes, so this report treats the whole listed file as the research unit.

## Important APIs/Data Structures
Exports debugger setup helpers used by config initialization, including routines to locate CDB/GDB/LLDB and parse version strings such as CDB first-line output. It operates on `Config` and `Debugger` values from `common.rs`.

## Control Flow
The module inspects explicit config first, then falls back to environment/PATH/platform-specific discovery. It invokes debugger commands to obtain versions, normalizes them into numeric forms, and stores them on the compiletest configuration for later ignore/gating decisions.

## Dependencies
Uses `std::env`, `std::process::Command`, `Arc`, `camino::Utf8Path`, and `crate::common::{Config, Debugger}`. Platform behavior matters, especially Windows CDB lookup.

## Integration Points
Consumed by compiletest configuration setup before debuginfo suites run; later directives and runner code use the discovered debugger paths/versions to select or skip tests.

## Risks
Discovery can accidentally select unexpected host tools from PATH, and version parsing is brittle across localized or changed debugger output. Windows-specific CDB probing may be sensitive to installation layout.

## Test/Build Signals
Signals come from `cargo check -p compiletest` and debuginfo suite runs such as `./x test tests/debuginfo` on hosts with debugger tooling installed.
