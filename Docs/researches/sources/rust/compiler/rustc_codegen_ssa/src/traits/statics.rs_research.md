# Research: sources/rust/compiler/rustc_codegen_ssa/src/traits/statics.rs

## Purpose
This file defines backend hooks for static allocation/codegen and static references from builders.

## Important APIs/data structures
`StaticCodegenMethods` exposes `codegen_static(def_id)`. `StaticBuilderMethods` exposes `get_static(def_id)` and `get_static_addr_of_mutable(def_id)`. It uses `DefId`, `ConstAllocation`, and `BackendTypes`.

## Control flow
There is no shared implementation. Mono item definition calls `codegen_static`, while MIR/rvalue code can fetch static addresses through builder/context methods.

## Dependencies
Dependencies include HIR definition IDs, MIR interpreter constant allocations, and backend associated value types.

## Integration points
`mono_item.rs` defines static mono items through `StaticCodegenMethods`. `BuilderMethods` inherits `StaticBuilderMethods`, enabling thread-local/static references and constant/static address lowering.

## Risks
Mutable statics may need distinct address handling or relocation treatment. Static allocation representation must match interpreter allocations and linker visibility.

## Test/build signals
Signals include static initialization tests, mutable/static address tests, thread-local tests, cross-crate static linkage tests, and relocation/object-file checks.
