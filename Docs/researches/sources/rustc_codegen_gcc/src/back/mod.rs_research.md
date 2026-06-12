# Research: sources/rustc_codegen_gcc/src/back/mod.rs

## Purpose

`back/mod.rs` is the backend module shim that exposes GCC backend write and LTO submodules.

## Important APIs/Data Structures

- `pub mod lto;` exposes fat-LTO support from `back/lto.rs`.
- `pub mod write;` exposes object, assembly, IR placeholder, and bitcode emission from `back/write.rs`.

## Control Flow

There is no runtime control flow in this file. It participates in Rust module resolution so callers can import `crate::back::lto` and `crate::back::write`.

## Dependencies

This file depends only on the existence of sibling `lto.rs` and `write.rs` modules.

## Integration Points

The crate-level backend implementation can route codegen and LTO operations through this public module boundary. It also keeps paths stable for imports such as `crate::back::write::codegen`.

## Risks

The file has little direct risk. Removing or renaming either module would break backend orchestration imports. Adding more backend modules here changes the public internal module surface.

## Test/Build Signals

Compilation of the crate is the primary signal. Any unresolved-module or unresolved-import errors in backend code would surface immediately.
