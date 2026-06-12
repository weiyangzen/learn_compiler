# Research: sources/rust/compiler/rustc_codegen_ssa/src/traits/declare.rs

## Purpose
This file defines predefinition hooks for backend declarations of functions and statics before full codegen.

## Important APIs/data structures
`PreDefineCodegenMethods<'tcx>` exposes `predefine_static` and `predefine_fn`, taking `DefId` or `Instance`, `Linkage`, `Visibility`, and the resolved symbol name.

## Control flow
There is no implementation logic here. `mono_item.rs` invokes these hooks during the predefinition phase for eligible mono items.

## Dependencies
Dependencies include HIR linkage attributes, `DefId`, monomorphized `Instance`, and mono item visibility.

## Integration points
Codegen contexts implement this trait to create backend-level declarations. Predefinition lets later references resolve symbols before definitions are emitted.

## Risks
Linkage, visibility, and symbol name must agree with later definitions. Predefining an item that is later emitted differently, such as naked functions, can create duplicate or invalid symbols.

## Test/build signals
Signals include symbol visibility tests, static/function declaration tests, link tests, incremental codegen tests, and cross-crate reference tests.
