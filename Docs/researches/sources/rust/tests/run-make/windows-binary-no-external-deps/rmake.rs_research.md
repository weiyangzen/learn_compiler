# Research: sources/rust/tests/run-make/windows-binary-no-external-deps/rmake.rs

## Purpose
- Run-make harness script for the `windows-binary-no-external-deps` test; it orchestrates compiler/tool invocations and assertions for that scenario.
- Scope note: this report is based only on the listed source file `sources/rust/tests/run-make/windows-binary-no-external-deps/rmake.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 21 source lines.

## Important APIs/Data Structures
- `fn main`

## Control Flow
- uses `rustc(...)`
- uses `run(...)`
- uses `cwd(...)`
- uses `input(...)`
- uses `env(...)`
- `rustc().input("hello.rs").run();`
- The `main` function is the scenario driver and fails the test through command assertions or explicit panics.

## Dependencies
- `use std::path::PathBuf;`
- `use std::process::Command;`
- `use run_make_support::{cwd, env_var, rustc};`
- test directive `//@ only-windows`

## Integration Points
- Integrated through compiletest run-make directory `sources/rust/tests/run-make/windows-binary-no-external-deps`.
- path category `run-make`
- path category `windows-binary-no-external-deps`

## Risks
- Windows-specific behavior can vary by target triple, linker flavor, registry-discovered tools, and platform libraries.

## Test/Build Signals
- contains 1 compiletest/rustdoc directive
- directive `//@ only-windows`
- pass/fail is driven by the run-make command sequence in `main`
