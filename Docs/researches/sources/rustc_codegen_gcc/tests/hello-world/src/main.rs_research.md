# Research: sources/rustc_codegen_gcc/tests/hello-world/src/main.rs

## Purpose

This binary is a minimal Cargo smoke test for linking an executable against a local library under the GCC backend.

## Important APIs and Data Structures

Important items are `use mylib::my_func` and a `main` that prints the function result.

## Control Flow

`main` calls `my_func(5, 10)` and writes the result with `println!`.

## Dependencies

It depends on the local `mylib` crate, Cargo, standard output formatting, and the LTO profiles in the manifest.

## Integration Points

It integrates with the hello-world manifest/lockfile and exercises multi-crate build, link, and runtime output paths.

## Risks

Risks include cross-crate symbol issues, LTO profile regressions, or stdout/test expectation drift.

## Test and Build Signals

The signal is a successful `cargo run --locked` under the GCC backend with the expected printed integer.
