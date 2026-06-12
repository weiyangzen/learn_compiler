# Research: sources/rust/tests/run-make/zero-extend-abi-param-passing/rmake.rs

## Purpose
- Run-make harness script for the `zero-extend-abi-param-passing` test; it orchestrates compiler/tool invocations and assertions for that scenario.
- Scope note: this report is based only on the listed source file `sources/rust/tests/run-make/zero-extend-abi-param-passing/rmake.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 18 source lines.

## Important APIs/Data Structures
- `fn main`

## Control Flow
- uses `rustc(...)`
- uses `run(...)`
- uses `input(...)`
- `rustc().input("param_passing.rs").opt_level("3").run();`
- `run("param_passing");`
- The `main` function is the scenario driver and fails the test through command assertions or explicit panics.

## Dependencies
- `use run_make_support::{build_native_static_lib_optimized, run, rustc};`
- test directive `//@ ignore-cross-compile`

## Integration Points
- Integrated through compiletest run-make directory `sources/rust/tests/run-make/zero-extend-abi-param-passing`.
- path category `run-make`
- path category `zero-extend-abi-param-passing`

## Risks
- Primary risk is fixture drift: small source changes can invalidate narrowly targeted rustdoc or run-make expectations.

## Test/Build Signals
- contains 1 compiletest/rustdoc directive
- directive `//@ ignore-cross-compile`
- pass/fail is driven by the run-make command sequence in `main`
