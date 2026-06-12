# Research: sources/rust/compiler/rustc_codegen_ssa/src/traits/mod.rs

## Purpose
This file is the public aggregation point for rustc_codegen_ssa backend traits. It declares trait modules, re-exports their main interfaces, and defines compound trait aliases used by shared codegen.

## Important APIs/data structures
It re-exports ABI, asm, backend, builder, const, coverage, debuginfo, declare, intrinsic, misc, statics, type, and write traits. `CodegenObject` aliases `Copy + fmt::Debug`. `CodegenMethods<'tcx>` combines layout, ABI, type, const, declare, static, asm, debug, misc, and base backend capabilities.

## Control flow
There is no runtime control flow. The file shapes trait visibility and generic bounds for the rest of the crate.

## Dependencies
Dependencies include Rust formatting, `Ty`, layout traits, `FnAbi`, and all sibling trait modules.

## Integration points
Most codegen files import `crate::traits::*`, making this file the central API surface for backend abstraction. Backend crates implement the re-exported traits to satisfy shared codegen.

## Risks
Changing trait aliases or exports can cause widespread compile failures. Adding bounds to `CodegenMethods` affects every backend. Since `CodegenObject` requires `Copy`, backend object handles must remain lightweight references/IDs.

## Test/build signals
The primary signal is full compiler/backend build success. Cross-backend crates are especially sensitive to re-export or trait-bound changes.
