# Research: sources/rust/compiler/rustc_mir_build/src/thir/mod.rs

## Purpose
This file is the module root for rustc MIR build's THIR support. It documents THIR as the typed high-level IR used to build MIR and declares the local submodules that lower, validate, inspect, and print THIR.

## Important APIs and Data Structures
The file itself exports no functions. Its important API is the module layout:

- `constant`, for THIR constant-related support.
- `cx`, for the HIR-to-THIR build context and body query implementation.
- `pattern`, for pattern lowering and match validation.
- `print`, public, for debug formatting of THIR.
- `util`, private helper routines shared by THIR lowering code.

The primary data structures are imported from `rustc_middle::thir` by the submodules rather than defined here.

## Control Flow
There is no runtime control flow in this module root. Compilation control flow is structural: consumers import `crate::thir::cx`, `crate::thir::pattern`, or `crate::thir::print`, and Rust module resolution loads the corresponding files.

## Dependencies
This file depends only on the sibling files that implement the declared modules. It establishes the visibility boundary: `print` is public, `util` is private, and the other modules are crate-visible or private according to their own contents.

## Integration Points
This root integrates THIR lowering into `rustc_mir_build`. Other crate components refer to `crate::thir` to access body construction, pattern checking, constants, and debug output.

The module comment states the architectural boundary: THIR should let MIR construction be separated from direct Rust source and compiler data structures, enabling more focused testing.

## Risks
Risks are mostly organizational. Changing module visibility can expose or hide compiler internals. Removing or renaming modules affects downstream `crate::thir::*` imports throughout `rustc_mir_build`.

Because this file is small, behavioral risks live in the submodules rather than here.

## Test and Build Signals
Build failures will be immediate if any declared module file is missing or if visibility changes break imports. There are no direct runtime tests for this file; successful compilation of `rustc_mir_build` is the main signal.
