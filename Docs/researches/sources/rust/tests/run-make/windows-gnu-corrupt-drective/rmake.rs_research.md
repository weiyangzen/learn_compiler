# Research: sources/rust/tests/run-make/windows-gnu-corrupt-drective/rmake.rs

## Purpose
- Run-make harness script for the `windows-gnu-corrupt-drective` test; it orchestrates compiler/tool invocations and assertions for that scenario.
- Scope note: this report is based only on the listed source file `sources/rust/tests/run-make/windows-gnu-corrupt-drective/rmake.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 14 source lines.

## Important APIs/Data Structures
- `fn main`

## Control Flow
- uses `rustc(...)`
- uses `run(...)`
- uses `input(...)`
- uses `output(...)`
- uses `arg(...)`
- `bare_rustc().input("fake-linker.rs").output("fake-linker").run();`
- `rustc()`
- The `main` function is the scenario driver and fails the test through command assertions or explicit panics.

## Dependencies
- `use run_make_support::{bare_rustc, rustc};`
- test directive `//@ only-windows-gnu`

## Integration Points
- Integrated through compiletest run-make directory `sources/rust/tests/run-make/windows-gnu-corrupt-drective`.
- path category `run-make`
- path category `windows-gnu-corrupt-drective`

## Risks
- Windows-specific behavior can vary by target triple, linker flavor, registry-discovered tools, and platform libraries.

## Test/Build Signals
- contains 1 compiletest/rustdoc directive
- directive `//@ only-windows-gnu`
- runtime/build assertions in the file determine pass/fail behavior
- pass/fail is driven by the run-make command sequence in `main`
