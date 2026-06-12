# Research: sources/rust/compiler/rustc/src/main.rs

## Purpose
This file is the minimal executable entry point for `rustc-main`. It enables `rustc_private`, optionally links jemalloc through `tikv_jemalloc_sys`, and delegates process execution to `rustc_driver::main()`.

## Important APIs/Data Structures
The only runtime API exposed here is `fn main() -> ExitCode`. Compile-time attributes include `#![feature(rustc_private)]` and `#![expect(unused_crate_dependencies)]`. The conditional `use tikv_jemalloc_sys as _` exists for link-time allocator override side effects.

## Control Flow
Execution enters `main`, which immediately returns the `ExitCode` from `rustc_driver::main()`. There is no argument handling or diagnostics in this file; all compiler driver behavior is delegated.

## Dependencies
The file depends directly on `rustc_driver` and optionally on `tikv_jemalloc_sys` when the `jemalloc` feature is enabled. The long allocator comment explains that jemalloc is linked via `jemalloc-sys` allocator symbol overriding rather than `#[global_allocator]`.

## Integration Points
This file is the process-level bridge between the `rustc-main` binary crate and the compiler driver crate. It also integrates with the manifest's optional allocator feature, which is used for CI and distribution builds.

## Risks
The allocator mechanism depends on using the crate so rustc observes `#[used]` symbols. Removing the apparently unused import can break allocator overriding. Because `rustc_private` and internal compiler crates are involved, this crate is tightly bound to the compiler build environment rather than a normal stable Rust binary.

## Test/Build Signals
Successful bootstrap and `rustc` invocation exercise this file. Allocator-related signals are indirect: build/link success with `jemalloc` enabled and runtime stability across the rustc/LLVM boundary.
