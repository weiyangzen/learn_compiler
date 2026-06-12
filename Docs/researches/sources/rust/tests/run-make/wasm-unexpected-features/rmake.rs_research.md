# Research: sources/rust/tests/run-make/wasm-unexpected-features/rmake.rs

## Purpose
- Run-make harness script for the `wasm-unexpected-features` test; it orchestrates compiler/tool invocations and assertions for that scenario.
- Scope note: this report is based only on the listed source file `sources/rust/tests/run-make/wasm-unexpected-features/rmake.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 28 source lines.

## Important APIs/Data Structures
- `fn main`
- `fn verify_features`

## Control Flow
- uses `rustc(...)`
- uses `run(...)`
- uses `target(...)`
- uses `input(...)`
- uses `output(...)`
- uses `link_arg(...)`
- `rustc_minicore().target("wasm32-wasip1").target_cpu("mvp").output("libminicore.rlib").run();`
- The `main` function is the scenario driver and fails the test through command assertions or explicit panics.

## Dependencies
- `use std::path::Path;`
- `use run_make_support::{path, rfs, rustc, rustc_minicore, wasmparser};`
- test directive `//@ needs-rust-lld`

## Integration Points
- Integrated through compiletest run-make directory `sources/rust/tests/run-make/wasm-unexpected-features`.
- path category `run-make`
- path category `wasm-unexpected-features`

## Risks
- Wasm assertions are sensitive to target features, linker defaults, exported/imported symbol naming, and LLVM tool output formatting.
- Unsafe or foreign-interface constructs make signatures and generated docs sensitive to ABI and safety rendering rules.

## Test/Build Signals
- contains 1 compiletest/rustdoc directive
- directive `//@ needs-rust-lld`
- pass/fail is driven by the run-make command sequence in `main`
