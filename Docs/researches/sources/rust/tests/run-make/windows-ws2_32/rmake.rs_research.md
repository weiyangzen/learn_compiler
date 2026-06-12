# Research: sources/rust/tests/run-make/windows-ws2_32/rmake.rs

## Purpose
- Run-make harness script for the `windows-ws2_32` test; it orchestrates compiler/tool invocations and assertions for that scenario.
- Scope note: this report is based only on the listed source file `sources/rust/tests/run-make/windows-ws2_32/rmake.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 26 source lines.

## Important APIs/Data Structures
- `fn main`
- `fn links_ws2_32`

## Control Flow
- uses `rustc(...)`
- uses `run(...)`
- uses `input(...)`
- `rustc().input("empty.rs").run();`
- `rustc().input("tcp.rs").run();`
- `assert!(!links_ws2_32("empty.exe"));`
- `assert!(links_ws2_32("tcp.exe"));`
- The `main` function is the scenario driver and fails the test through command assertions or explicit panics.

## Dependencies
- `use run_make_support::object::read::Object;`
- `use run_make_support::object::{self};`
- `use run_make_support::{rfs, rustc};`
- test directive `//@ only-msvc`

## Integration Points
- Integrated through compiletest run-make directory `sources/rust/tests/run-make/windows-ws2_32`.
- path category `run-make`
- path category `windows-ws2_32`

## Risks
- Windows-specific behavior can vary by target triple, linker flavor, registry-discovered tools, and platform libraries.

## Test/Build Signals
- contains 1 compiletest/rustdoc directive
- directive `//@ only-msvc`
- runtime/build assertions in the file determine pass/fail behavior
- pass/fail is driven by the run-make command sequence in `main`
