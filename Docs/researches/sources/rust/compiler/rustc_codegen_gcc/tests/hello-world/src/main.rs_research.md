# Research: sources/rust/compiler/rustc_codegen_gcc/tests/hello-world/src/main.rs

## Purpose

`main.rs` is the executable side of the hello-world Cargo smoke test. It calls the local `mylib` crate to exercise binary compilation, dependency linkage, and basic runtime execution.

## Important APIs/Data Structures

The main API is the crate entry point `fn main()`, which uses the imported `mylib::my_func` function and standard output/assertion behavior present in the file.

## Control Flow

Cargo builds the local library dependency, compiles this binary with the GCC backend, links both artifacts, and runs the executable when invoked through the test wrapper.

## Dependencies

Dependencies are the adjacent `mylib` package, Cargo manifests/lockfiles, standard library support, and the external GCC backend wrapper.

## Integration Points

This file integrates the smoke test into Cargo's binary workflow, checking that rustc_codegen_gcc works outside the custom no-std lang-test harness.

## Risks

Risks are basic but important: a failure can reveal broken path dependency handling, symbol resolution, binary startup, or integer call ABI.

## Test/Build Signals

Signals are successful Cargo build/run under rustc_codegen_gcc and expected output or assertion behavior from the call to `mylib`.
