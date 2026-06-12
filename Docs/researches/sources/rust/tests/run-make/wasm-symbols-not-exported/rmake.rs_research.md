# Research: sources/rust/tests/run-make/wasm-symbols-not-exported/rmake.rs

## Purpose
- Run-make harness script for the `wasm-symbols-not-exported` test; it orchestrates compiler/tool invocations and assertions for that scenario.
- Scope note: this report is based only on the listed source file `sources/rust/tests/run-make/wasm-symbols-not-exported/rmake.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 38 source lines.

## Important APIs/Data Structures
- `fn main`
- `fn verify_symbols`

## Control Flow
- uses `rustc(...)`
- uses `run(...)`
- uses `target(...)`
- uses `input(...)`
- `rustc().input("foo.rs").target("wasm32-wasip1").run();`
- `rustc().input("foo.rs").target("wasm32-wasip1").opt().run();`
- `rustc().input("bar.rs").target("wasm32-wasip1").run();`
- The `main` function is the scenario driver and fails the test through command assertions or explicit panics.

## Dependencies
- `use std::path::Path;`
- `use run_make_support::{rfs, rustc, wasmparser};`
- test directive `//@ only-wasm32-wasip1`

## Integration Points
- Integrated through compiletest run-make directory `sources/rust/tests/run-make/wasm-symbols-not-exported`.
- path category `run-make`
- path category `wasm-symbols-not-exported`

## Risks
- Wasm assertions are sensitive to target features, linker defaults, exported/imported symbol naming, and LLVM tool output formatting.

## Test/Build Signals
- contains 1 compiletest/rustdoc directive
- directive `//@ only-wasm32-wasip1`
- pass/fail is driven by the run-make command sequence in `main`
