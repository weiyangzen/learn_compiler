# Research: sources/rust/compiler/rustc_macros/build.rs

## Purpose

`build.rs` prevents accidental direct builds of `rustc_macros` outside rustc bootstrap unless the caller explicitly opts in with `RUSTC_BOOTSTRAP`.

## Important APIs and Data Structures

- `cargo:rerun-if-changed=build.rs` limits file-change reruns.
- `cargo:rerun-if-env-changed=RUSTC_BOOTSTRAP` ties the build decision to that environment variable.
- `std::env::var("RUSTC_BOOTSTRAP")` determines whether to allow the build.

## Control Flow

The script prints Cargo rerun hints, checks for `RUSTC_BOOTSTRAP`, and returns normally when it exists. If the variable is absent, it prints an error and two help messages to stderr, then panics with `wrong command used for building`.

## Dependencies

It uses only the Rust standard library and Cargo build-script output conventions.

## Integration Points

Rustc bootstrap sets the expected environment for compiler-internal crates. Developers trying to build this crate directly receive a pointer to the rustc dev guide or can explicitly set `RUSTC_BOOTSTRAP` when they understand the implications.

## Risks

Overly broad local `RUSTC_BOOTSTRAP` use can hide unsupported build workflows. Changing the environment gate could let users build compiler-internal macros with an incompatible toolchain.

## Test and Build Signals

Signals are build-script behavior: direct `cargo check` without `RUSTC_BOOTSTRAP` should fail with the intended message, while bootstrap or explicit `RUSTC_BOOTSTRAP` should allow compilation to proceed.
