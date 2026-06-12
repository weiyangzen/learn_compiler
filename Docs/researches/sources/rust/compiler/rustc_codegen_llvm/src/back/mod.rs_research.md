# Research: sources/rust/compiler/rustc_codegen_llvm/src/back/mod.rs

## Purpose

`back/mod.rs` is the module declaration hub for the LLVM backend's back-end phase. It exposes archive, LTO, target-machine ownership, and write support to the rest of `rustc_codegen_llvm`, while keeping LLVM self-profiling callbacks private to the `back` module.

## Important APIs and Data Structures

- Public crate modules: `archive`, `lto`, `owned_target_machine`, and `write`.
- Private module: `profiling`, used internally by `write.rs` for LLVM pass self-profiling callbacks.

## Control Flow

There is no runtime control flow in this file. Its compile-time effect is to include the submodules and set their visibility. Consumers outside `back` can import the public crate modules, while only sibling modules inside `back` can use `profiling`.

## Dependencies

This module depends on the presence of `archive.rs`, `lto.rs`, `owned_target_machine.rs`, `profiling.rs`, and `write.rs` in the same directory. It has no direct external crate imports.

## Integration Points

The top-level LLVM backend imports `back::archive`, `back::lto`, `back::owned_target_machine`, and `back::write` through these declarations. `write.rs` reaches the private `profiling` module as `crate::back::profiling`.

## Risks

The main risks are visibility mistakes and module graph breakage. Making `profiling` public would expand the API surface unnecessarily, while hiding one of the public modules would break backend integration. Renaming or moving a back-end file must be reflected here.

## Test and Build Signals

The primary signal is successful compilation of `rustc_codegen_llvm`. Any missing module, incorrect visibility, or unresolved import in the back-end submodules should surface as a Rust compile error.
