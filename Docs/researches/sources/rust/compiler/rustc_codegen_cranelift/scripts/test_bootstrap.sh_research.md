# Research: sources/rust/compiler/rustc_codegen_cranelift/scripts/test_bootstrap.sh

## Purpose

`test_bootstrap.sh` verifies that cg_clif can bootstrap Rust's standard library inside a rust-lang/rust checkout.

## Important APIs/Data Structures

The script sources `setup_rust_fork.sh`, replaces the rust checkout's `compiler/rustc_codegen_cranelift` Cargo files and `src` with the local ones, then runs `./x.py build --stage 1 library/std`.

## Control Flow

Control flow is linear: change to the cg_clif root, set up the rust fork, enter it, remove old cg_clif files from the rust subtree, copy local backend sources in, build stage 1 std, and return.

## Dependencies

Dependencies include bash, `setup_rust_fork.sh`, a working rust checkout, local `Cargo.*` and `src`, and Rust bootstrap.

## Integration Points

It integrates with broader validation that cg_clif works inside rust's bootstrap environment rather than only as a standalone backend.

## Risks

Risks include copying only Cargo files and `src` while other local files may matter, bootstrap changes, and the heavy runtime cost of a stage 1 std build.

## Test/Build Signals

Signals are successful completion of `./x.py build --stage 1 library/std` with cg_clif sources installed in the rust checkout.
